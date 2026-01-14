# TypeScript SDK 深度实现解析

## SDK 概览

TypeScript SDK 为 TypeScript/JavaScript 开发者提供了完整的 Opik 集成方案，支持 Node.js 环境和浏览器环境。

### 核心特性
- **类型安全**：完整的 TypeScript 类型定义
- **异步优先**：所有操作都是异步的
- **批处理优化**：高效的批量消息处理
- **装饰器支持**：支持类装饰器和装饰器工厂
- **流式支持**：支持流式数据处理
- **零依赖**：最小化外部依赖

## 项目结构

```
typescript/
├── src/
│   ├── opik/                    # 主要 SDK 代码
│   │   ├── OpikClient.ts        # 核心客户端
│   │   ├── decorators/          # 装饰器实现
│   │   ├── api_objects/         # API 对象
│   │   ├── rest_api/            # REST API 客户端（自动生成）
│   │   ├── message_processing/  # 消息处理
│   │   ├── batch_queues/        # 批处理队列
│   │   ├── integrations/        # 第三方集成
│   │   ├── types/               # 类型定义
│   │   └── utils/               # 工具函数
│   └── index.ts                 # 入口文件
├── package.json
├── tsconfig.json
└── README.md
```

## 核心架构

### 1. 客户端主类

```typescript
// src/opik/OpikClient.ts
import { OpikApiClientTemp } from './rest_api/opik_api_client';
import { TraceBatchQueue } from './batch_queues/trace_batch_queue';
import { SpanBatchQueue } from './batch_queues/span_batch_queue';
import { DatasetBatchQueue } from './batch_queues/dataset_batch_queue';
import { loadConfig, OpikConfig } from './utils/config';
import { Trace, TraceData } from './api_objects/trace';
import { Span, SpanData } from './api_objects/span';
import { Dataset } from './api_objects/dataset';

export class OpikClient {
  public api: OpikApiClientTemp;
  public config: OpikConfig;

  // 批处理队列
  public spanBatchQueue: SpanBatchQueue;
  public traceBatchQueue: TraceBatchQueue;
  public spanFeedbackScoresBatchQueue: SpanFeedbackScoresBatchQueue;
  public traceFeedbackScoresBatchQueue: TraceFeedbackScoresBatchQueue;
  public datasetBatchQueue: DatasetBatchQueue;

  constructor(explicitConfig?: Partial<OpikConfig>) {
    // 1. 加载配置
    this.config = loadConfig(explicitConfig);

    // 2. 初始化 API 客户端
    this.api = new OpikApiClientTemp({
      apiKey: this.config.apiKey,
      baseUrl: this.config.url,
      workspace: this.config.workspace,
    });

    // 3. 初始化批处理队列
    this.spanBatchQueue = new SpanBatchQueue(this.api, this.config.batchDelay);
    this.traceBatchQueue = new TraceBatchQueue(this.api, this.config.batchDelay);
    this.spanFeedbackScoresBatchQueue = new SpanFeedbackScoresBatchQueue(
      this.api,
      this.config.batchDelay
    );
    this.traceFeedbackScoresBatchQueue = new TraceBatchQueue(
      this.api,
      this.config.batchDelay
    );
    this.datasetBatchQueue = new DatasetBatchQueue(this.api, this.config.batchDelay);
  }

  // ==================== 追踪 API ====================

  async trace(traceData: TraceData): Promise<Trace> {
    const trace = new Trace(traceData, this);

    // 添加到批处理队列
    this.traceBatchQueue.create(traceData);

    return trace;
  }

  async span(spanData: SpanData): Promise<Span> {
    const span = new Span(spanData, this);

    // 添加到批处理队列
    this.spanBatchQueue.create(spanData);

    return span;
  }

  async logTraceFeedbackScore(params: {
    traceId: string;
    name: string;
    score: number;
    categoryName?: string;
    reason?: string;
  }): Promise<void> {
    this.traceFeedbackScoresBatchQueue.create({
      traceId: params.traceId,
      name: params.name,
      score: params.score,
      categoryName: params.categoryName,
      reason: params.reason,
    });
  }

  async logSpanFeedbackScore(params: {
    spanId: string;
    name: string;
    score: number;
    categoryName?: string;
    reason?: string;
  }): Promise<void> {
    this.spanFeedbackScoresBatchQueue.create({
      spanId: params.spanId,
      name: params.name,
      score: params.score,
      categoryName: params.categoryName,
      reason: params.reason,
    });
  }

  // ==================== 数据集 API ====================

  async createDataset(name: string, description?: string): Promise<Dataset> {
    const dataset = new Dataset(
      {
        name,
        description,
      },
      this
    );

    return dataset;
  }

  async getDataset(name: string): Promise<Dataset> {
    const response = await this.api.datasets.getDatasetByIdentifier({
      datasetName: name,
    });

    return new Dataset(response, this);
  }

  // ==================== 工具方法 ====================

  async flush(timeout?: number): Promise<void> {
    // 等待所有批处理队列刷新
    await Promise.all([
      this.traceBatchQueue.flush(),
      this.spanBatchQueue.flush(),
      this.spanFeedbackScoresBatchQueue.flush(),
      this.traceFeedbackScoresBatchQueue.flush(),
      this.datasetBatchQueue.flush(),
    ]);
  }

  async end(timeout?: number): Promise<void> {
    await this.flush(timeout);
  }
}

// 导出默认客户端实例
let defaultClient: OpikClient | null = null;

export function getOpikClient(config?: Partial<OpikConfig>): OpikClient {
  if (!defaultClient) {
    defaultClient = new OpikClient(config);
  }
  return defaultClient;
}
```

## 装饰器系统

### 1. track 装饰器

```typescript
// src/opik/decorators/track.ts
import { OpikClient, getOpikClient } from '../OpikClient';
import { TraceData, SpanData } from '../api_objects';
import { AsyncLocalStorage } from 'async_hooks';

export interface TrackOptions {
  name?: string;
  type?: string;
  tags?: string[];
  metadata?: Record<string, any>;
  captureInput?: boolean;
  captureOutput?: boolean;
  projectName?: string;
}

type OriginalFunction = (...args: any[]) => any | Promise<any>;

const asyncLocalStorage = new AsyncLocalStorage<{
  traceId?: string;
  parentSpanId?: string;
}>();

export function track(
  optionsOrOriginalFunction: TrackOptions | OriginalFunction,
  originalFunction?: OriginalFunction
): OriginalFunction | ((...args: any[]) => any) {
  // 处理重载情况：装饰器直接应用于函数
  if (typeof optionsOrOriginalFunction === 'function') {
    return executeTrack({}, optionsOrOriginalFunction);
  }

  return function (target: any, context?: any) {
    // 处理新的装饰器 API（类方法装饰器）
    if (
      context &&
      typeof context === 'object' &&
      'kind' in context &&
      context.kind === 'method'
    ) {
      const originalMethod = target;
      return executeTrack(optionsOrOriginalFunction, originalMethod);
    }

    // 处理传统装饰器 API
    return function (...args: any[]) {
      const [, , descriptor] = args as [object, string, PropertyDescriptor];

      const originalMethod = descriptor.value;
      descriptor.value = executeTrack(optionsOrOriginalFunction, originalMethod);
      return descriptor;
    };
  };
}

function executeTrack(
  options: TrackOptions,
  originalMethod: OriginalFunction
): OriginalFunction {
  return async function (...args: any[]) {
    const opik = getOpikClient();
    const context = asyncLocalStorage.getStore() || {};

    try {
      // 创建或使用现有 trace
      let traceId = context.traceId;
      let trace: any;

      if (!traceId) {
        // 创建新的 trace
        const traceData: TraceData = {
          id: generateId(),
          name: options.name || originalMethod.name,
          projectName: options.projectName,
          tags: options.tags,
          metadata: options.metadata,
          startTime: new Date().toISOString(),
        };

        trace = await opik.trace(traceData);
        traceId = trace.id;

        // 更新上下文
        asyncLocalStorage.run({ traceId }, () => {
          // 在 trace 上下文中执行
        });
      }

      // 创建 span
      const spanData: SpanData = {
        id: generateId(),
        traceId: traceId,
        parentSpanId: context.parentSpanId,
        name: options.name || originalMethod.name,
        type: options.type || 'general',
        startTime: new Date().toISOString(),
        tags: options.tags,
        metadata: options.metadata,
      };

      if (options.captureInput !== false) {
        spanData.input = extractInput(originalMethod, args);
      }

      const span = await opik.span(spanData);

      try {
        // 执行原始方法
        const result = await originalMethod.apply(this, args);

        // 捕获输出
        if (options.captureOutput !== false) {
          span.output = formatOutput(result);
        }

        span.endTime = new Date().toISOString();

        return result;
      } catch (error) {
        // 处理错误
        span.error = {
          message: error instanceof Error ? error.message : String(error),
          stack: error instanceof Error ? error.stack : undefined,
        };
        span.endTime = new Date().toISOString();

        throw error;
      }
    } catch (error) {
      console.error('Opik tracking error:', error);
      throw error;
    }
  };
}

function extractInput(func: OriginalFunction, args: any[]): any {
  try {
    // 获取函数参数名
    const functionString = func.toString();
    const parameterNames =
      functionString
        .match(/\(([^)]*)\)/)?.[1]
        ?.split(',')
        .map((param) => param.trim())
        .filter((param) => param) || [];

    // 构建输入对象
    const input: Record<string, any> = {};
    parameterNames.forEach((name, index) => {
      if (index < args.length) {
        input[name] = args[index];
      }
    });

    return input;
  } catch (error) {
    return args;
  }
}

function formatOutput(output: any): any {
  if (output === undefined) {
    return null;
  }

  if (typeof output === 'string' || typeof output === 'number' || typeof output === 'boolean') {
    return output;
  }

  try {
    return JSON.parse(JSON.stringify(output));
  } catch (error) {
    return String(output);
  }
}

function generateId(): string {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function (c) {
    const r = (Math.random() * 16) | 0;
    const v = c === 'x' ? r : (r & 0x3) | 0x8;
    return v.toString(16);
  });
}
```

### 2. 类装饰器示例

```typescript
// 使用类方法装饰器
class MyLLMService {
  @track({ name: 'chat_completion', tags: ['llm', 'chat'] })
  async chatCompletion(messages: ChatMessage[]): Promise<string> {
    // 实现聊天完成逻辑
    return 'response';
  }

  @track({ name: 'text_generation', type: 'llm' })
  async generateText(prompt: string): Promise<string> {
    // 实现文本生成逻辑
    return 'generated text';
  }
}

// 使用装饰器工厂
class MyAgent {
  @track((context) => ({
    name: `agent_${context.methodName}`,
    metadata: { class: 'MyAgent' },
  }))
  async performAction(action: string): Promise<void> {
    // 实现智能体动作
  }
}
```

## 批处理队列系统

### 1. TraceBatchQueue

```typescript
// src/opik/batch_queues/trace_batch_queue.ts
import { OpikApiClientTemp } from '../rest_api/opik_api_client';
import { TraceData } from '../api_objects/trace';

export class TraceBatchQueue {
  private delay: number;
  private items: TraceData[] = [];
  private timeoutId: NodeJS.Timeout | null = null;
  private client: OpikApiClientTemp;

  constructor(client: OpikApiClientTemp, delay: number = 300) {
    this.client = client;
    this.delay = delay;
  }

  create(traceData: TraceData): void {
    // 添加到队列
    this.items.push(traceData);

    // 设置或重置定时器
    if (this.timeoutId) {
      clearTimeout(this.timeoutId);
    }

    this.timeoutId = setTimeout(() => {
      this.flush();
    }, this.delay);
  }

  async flush(): Promise<void> {
    if (this.items.length === 0) {
      return;
    }

    // 获取当前批次
    const batch = this.items.splice(0, this.items.length);

    try {
      // 批量发送到 API
      await this.client.traces.createTraceBatch({
        traces: batch.map((trace) => ({
          id: trace.id,
          name: trace.name,
          projectName: trace.projectName,
          startTime: trace.startTime,
          endTime: trace.endTime,
          input: trace.input,
          output: trace.output,
          metadata: trace.metadata,
          tags: trace.tags,
          feedbackScores: trace.feedbackScores,
          createdBy: trace.createdBy,
          errorInfo: trace.errorInfo,
          threadId: trace.threadId,
          attachments: trace.attachments,
        })),
      });
    } catch (error) {
      console.error('Failed to flush trace batch:', error);
      // 可以选择重新排队或丢弃
    }
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }
}
```

### 2. SpanBatchQueue

```typescript
// src/opik/batch_queues/span_batch_queue.ts
import { OpikApiClientTemp } from '../rest_api/opik_api_client';
import { SpanData } from '../api_objects/span';

export class SpanBatchQueue {
  private delay: number;
  private items: SpanData[] = [];
  private timeoutId: NodeJS.Timeout | null = null;
  private client: OpikApiClientTemp;

  constructor(client: OpikApiClientTemp, delay: number = 300) {
    this.client = client;
    this.delay = delay;
  }

  create(spanData: SpanData): void {
    this.items.push(spanData);

    if (this.timeoutId) {
      clearTimeout(this.timeoutId);
    }

    this.timeoutId = setTimeout(() => {
      this.flush();
    }, this.delay);
  }

  async flush(): Promise<void> {
    if (this.items.length === 0) {
      return;
    }

    const batch = this.items.splice(0, this.items.length);

    try {
      await this.client.spans.createSpanBatch({
        spans: batch.map((span) => ({
          id: span.id,
          traceId: span.traceId,
          parentSpanId: span.parentSpanId,
          name: span.name,
          type: span.type,
          startTime: span.startTime,
          endTime: span.endTime,
          input: span.input,
          output: span.output,
          metadata: span.metadata,
          tags: span.tags,
          usage: span.usage,
          feedbackScores: span.feedbackScores,
          model: span.model,
          provider: span.provider,
          errorInfo: span.errorInfo,
          totalCost: span.totalCost,
          attachments: span.attachments,
        })),
      });
    } catch (error) {
      console.error('Failed to flush span batch:', error);
    }
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }
}
```

## API 对象

### 1. Trace 对象

```typescript
// src/opik/api_objects/trace/trace.ts
import { OpikClient } from '../../OpikClient';
import { TraceData } from './trace_data';
import { Span } from '../span/span';

export class Trace {
  public readonly id: string;
  private client: OpikClient;
  private data: TraceData;

  constructor(data: TraceData, client: OpikClient) {
    this.id = data.id;
    this.data = data;
    this.client = client;
  }

  // 创建子跨度
  createChildSpan(data: Partial<TraceData>): Span {
    const spanData = {
      id: generateId(),
      traceId: this.id,
      parentSpanId: data.parentSpanId,
      name: data.name,
      type: data.type || 'general',
      startTime: data.startTime || new Date().toISOString(),
      input: data.input,
      output: data.output,
      metadata: data.metadata,
      tags: data.tags,
    };

    return new Span(spanData, this.client);
  }

  // 更新追踪数据
  async update(updateData: Partial<TraceData>): Promise<void> {
    await this.client.api.traces.updateTrace({
      traceId: this.id,
      name: updateData.name,
      endTime: updateData.endTime,
      output: updateData.output,
      metadata: updateData.metadata,
      tags: updateData.tags,
      feedbackScores: updateData.feedbackScores,
    });
  }

  // 添加反馈分数
  async addFeedbackScore(params: {
    name: string;
    score: number;
    categoryName?: string;
    reason?: string;
  }): Promise<void> {
    await this.client.logTraceFeedbackScore({
      traceId: this.id,
      ...params,
    });
  }
}

function generateId(): string {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function (c) {
    const r = (Math.random() * 16) | 0;
    const v = c === 'x' ? r : (r & 0x3) | 0x8;
    return v.toString(16);
  });
}
```

### 2. Span 对象

```typescript
// src/opik/api_objects/span/span.ts
import { OpikClient } from '../../OpikClient';
import { SpanData } from './span_data';

export class Span {
  public readonly id: string;
  public readonly traceId: string;
  private client: OpikClient;
  private data: SpanData;

  constructor(data: SpanData, client: OpikClient) {
    this.id = data.id;
    this.traceId = data.traceId;
    this.data = data;
    this.client = client;
  }

  // 更新跨度数据
  async update(updateData: Partial<SpanData>): Promise<void> {
    await this.client.api.spans.updateSpan({
      spanId: this.id,
      name: updateData.name,
      endTime: updateData.endTime,
      output: updateData.output,
      metadata: updateData.metadata,
      tags: updateData.tags,
      usage: updateData.usage,
    });
  }

  // 结束跨度
  async end(endData?: Partial<SpanData>): Promise<void> {
    await this.update({
      endTime: new Date().toISOString(),
      ...endData,
    });
  }

  // 添加反馈分数
  async addFeedbackScore(params: {
    name: string;
    score: number;
    categoryName?: string;
    reason?: string;
  }): Promise<void> {
    await this.client.logSpanFeedbackScore({
      spanId: this.id,
      ...params,
    });
  }
}
```

### 3. Dataset 对象

```typescript
// src/opik/api_objects/dataset/dataset.ts
import { OpikClient } from '../../OpikClient';

export interface DatasetItem {
  id: string;
  input: any;
  expectedOutput?: any;
  metadata?: Record<string, any>;
}

export class Dataset {
  private client: OpikClient;
  private data: {
    name: string;
    description?: string;
    id?: string;
  };

  constructor(
    data: { name: string; description?: string; id?: string },
    client: OpikClient
  ) {
    this.data = data;
    this.client = client;
  }

  // 获取数据集 ID
  async getId(): Promise<string> {
    if (this.data.id) {
      return this.data.id;
    }

    const response = await this.client.api.datasets.getDatasetByIdentifier({
      datasetName: this.data.name,
    });

    this.data.id = response.id;
    return response.id;
  }

  // 添加数据项
  async insert(items: DatasetItem[]): Promise<void> {
    const datasetId = await this.getId();

    // 分批插入
    const batchSize = 100;
    for (let i = 0; i < items.length; i += batchSize) {
      const batch = items.slice(i, i + batchSize);

      await this.client.api.datasets.insertDatasetItems({
        datasetId,
        items: batch,
      });
    }
  }

  // 获取数据项
  async getItems(limit: number = 1000): Promise<DatasetItem[]> {
    const datasetId = await this.getId();

    const response = await this.client.api.datasets.getDatasetItems({
      datasetId,
      limit,
    });

    return response.items;
  }
}
```

## 配置管理

```typescript
// src/opik/utils/config.ts
export interface OpikConfig {
  apiKey: string;
  url: string;
  workspace: string;
  projectName?: string;
  batchDelay: number;
}

const DEFAULT_CONFIG: Partial<OpikConfig> = {
  url: process.env.OPIK_HOST || 'http://localhost:8080',
  batchDelay: 300, // 300ms
};

export function loadConfig(explicit?: Partial<OpikConfig>): OpikConfig {
  // 优先级：显式参数 > 环境变量 > 配置文件 > 默认值

  const envConfig = loadFromEnv();
  const fileConfig = loadFromConfigFile();

  return {
    ...DEFAULT_CONFIG,
    ...fileConfig,
    ...envConfig,
    ...explicitConfig,
  };
}

function loadFromEnv(): Partial<OpikConfig> {
  return {
    apiKey: process.env.OPIK_API_KEY,
    url: process.env.OPIK_HOST,
    workspace: process.env.OPIK_WORKSPACE,
    projectName: process.env.OPIK_PROJECT_NAME,
  };
}

function loadFromConfigFile(): Partial<OpikConfig> {
  try {
    const configPath = process.env.OPIK_CONFIG_PATH || '~/.opik/config.json';
    const resolvedPath = expandPath(configPath);

    if (fs.existsSync(resolvedPath)) {
      const configContent = fs.readFileSync(resolvedPath, 'utf-8');
      return JSON.parse(configContent);
    }
  } catch (error) {
    console.warn('Failed to load config file:', error);
  }

  return {};
}

function expandPath(path: string): string {
  if (path.startsWith('~/')) {
    return path.replace('~', os.homedir());
  }
  return path;
}
```

## 使用示例

### 1. 基本追踪

```typescript
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: 'your_api_key',
  workspace: 'your_workspace',
  url: 'http://localhost:8080',
});

// 使用装饰器追踪函数
class MyLLMService {
  @track({ name: 'chat_completion', tags: ['llm'] })
  async chatCompletion(messages: any[]): Promise<string> {
    // 调用 LLM API
    return 'response';
  }

  @track({ name: 'text_generation', type: 'llm' })
  async generateText(prompt: string): Promise<string> {
    // 生成文本
    return 'generated text';
  }
}

// 使用服务
const service = new MyLLMService();
await service.chatCompletion([{ role: 'user', content: 'Hello' }]);
```

### 2. 手动追踪

```typescript
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: 'your_api_key',
  workspace: 'your_workspace',
});

// 手动创建追踪
const trace = await opik.trace({
  id: 'trace_1',
  name: 'my_operation',
  projectName: 'my_project',
  startTime: new Date().toISOString(),
});

try {
  // 执行操作
  const result = await someOperation();

  // 更新追踪
  await trace.update({
    endTime: new Date().toISOString(),
    output: { result },
  });
} catch (error) {
  await trace.update({
    endTime: new Date().toISOString(),
    error: {
      message: error.message,
      stack: error.stack,
    },
  });
}
```

### 3. 数据集操作

```typescript
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: 'your_api_key',
  workspace: 'your_workspace',
});

// 创建数据集
const dataset = await opik.createDataset('my_dataset', 'My test dataset');

// 添加数据项
await dataset.insert([
  {
    id: 'item_1',
    input: { question: 'What is 2+2?' },
    expectedOutput: '4',
  },
  {
    id: 'item_2',
    input: { question: 'What is the capital of France?' },
    expectedOutput: 'Paris',
  },
]);

// 获取数据项
const items = await dataset.getItems();
console.log(items);
```

### 4. 反馈分数

```typescript
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: 'your_api_key',
  workspace: 'your_workspace',
});

// 添加追踪反馈分数
await opik.logTraceFeedbackScore({
  traceId: 'trace_1',
  name: 'quality_score',
  score: 0.9,
  categoryName: 'quality',
  reason: 'High quality response',
});

// 添加跨度反馈分数
await opik.logSpanFeedbackScore({
  spanId: 'span_1',
  name: 'relevance_score',
  score: 0.8,
  categoryName: 'relevance',
  reason: 'Relevant to the query',
});
```

## 集成示例

### 1. OpenAI 集成

```typescript
import OpenAI from 'openai';
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: process.env.OPIK_API_KEY!,
  workspace: process.env.OPIK_WORKSPACE!,
});

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

class TrackedOpenAIClient {
  @track({ name: 'openai_chat', tags: ['openai', 'chat'] })
  async chatCompletion(messages: any[], options?: any): Promise<string> {
    const completion = await openai.chat.completions.create({
      messages,
      ...options,
    });

    return completion.choices[0].message.content || '';
  }

  @track({ name: 'openai_completion', tags: ['openai', 'completion'] })
  async completion(prompt: string, options?: any): Promise<string> {
    const completion = await openai.completions.create({
      prompt,
      ...options,
    });

    return completion.choices[0].text || '';
  }
}
```

### 2. LangChain 集成

```typescript
import { ChatOpenAI } from '@langchain/openai';
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: process.env.OPIK_API_KEY!,
  workspace: process.env.OPIK_WORKSPACE!,
});

class TrackedChatOpenAI extends ChatOpenAI {
  constructor(fields: any) {
    super(fields);
  }

  @track({ name: 'langchain_chat', tags: ['langchain', 'chat'] })
  async _call(messages: any[], _kwargs?: any): Promise<string> {
    return super._call(messages, _kwargs);
  }
}
```

### 3. Vercel AI SDK 集成

```typescript
import { createOpenAI } from '@ai-sdk/openai';
import { streamText } from 'ai';
import { OpikClient } from '@comet-labs/opik';

const opik = new OpikClient({
  apiKey: process.env.OPIK_API_KEY!,
  workspace: process.env.OPIK_WORKSPACE!,
});

export async function generateText(prompt: string) {
  const openai = createOpenAI({ apiKey: process.env.OPENAI_API_KEY });

  const result = await streamText({
    model: openai('gpt-3.5-turbo'),
    prompt,
  });

  return result.textStream;
}
```

## 最佳实践

### 1. 配置管理

```typescript
// 使用环境变量
const opik = new OpikClient({
  apiKey: process.env.OPIK_API_KEY!,
  workspace: process.env.OPIK_WORKSPACE!,
  url: process.env.OPIK_URL || 'http://localhost:8080',
});

// 或使用配置文件
const config = require('./opik.config.json');
const opik = new OpikClient(config);
```

### 2. 异常处理

```typescript
@track({ name: 'my_function' })
async function myFunction() {
  try {
    const result = await riskyOperation();
    return result;
  } catch (error) {
    // 错误会自动被捕获并记录
    throw error;
  }
}
```

### 3. 性能优化

```typescript
// 1. 减少元数据
@track({
  name: 'efficient_function',
  tags: ['important'], // 只保留必要的标签
  metadata: { key: 'value' }, // 只保留必要的元数据
})
async function efficientFunction() {
  // 实现
}

// 2. 关闭输入/输出捕获
@track({
  captureInput: false, // 不捕获输入
  captureOutput: false, // 不捕获输出
})
async function noCaptureFunction() {
  // 实现
}

// 3. 手动控制追踪
const trace = await opik.trace({ name: 'manual_trace' });
// 手动添加跨度
const span = trace.createChildSpan({ name: 'child_span' });
// 完成后刷新
await opik.flush();
```

### 4. 类型安全

```typescript
// 使用类型定义
interface MyTraceData extends TraceData {
  customField: string;
}

@track()
async function myFunction(): Promise<MyTraceData> {
  // 实现
  return {
    id: 'trace_1',
    name: 'my_trace',
    customField: 'custom_value',
  } as MyTraceData;
}
```

## 性能监控

```typescript
// 监控批处理队列状态
class QueueMonitor {
  constructor(private client: OpikClient) {}

  getQueueStats() {
    return {
      traceQueueSize: this.client.traceBatchQueue.getQueueSize(),
      spanQueueSize: this.client.spanBatchQueue.getQueueSize(),
      pendingFlushes: this.client.traceBatchQueue.getPendingFlushes(),
    };
  }

  async waitForFlush(timeout: number = 5000): Promise<void> {
    const startTime = Date.now();

    while (Date.now() - startTime < timeout) {
      const stats = this.getQueueStats();

      if (
        stats.traceQueueSize === 0 &&
        stats.spanQueueSize === 0 &&
        stats.pendingFlushes === 0
      ) {
        return;
      }

      await new Promise((resolve) => setTimeout(resolve, 100));
    }

    throw new Error('Timeout waiting for flush');
  }
}
```

## 总结

TypeScript SDK 是 Opik 的 JavaScript/TypeScript 客户端，具有以下特点：

1. **类型安全**：完整的 TypeScript 类型定义，支持泛型和接口
2. **异步优先**：所有操作都是异步的，支持 Promise 和 async/await
3. **批处理优化**：高效的批处理队列，减少网络请求
4. **装饰器支持**：支持现代装饰器语法和传统装饰器 API
5. **灵活配置**：支持环境变量、配置文件和代码配置
6. **丰富集成**：支持主流 JavaScript LLM 框架
7. **性能监控**：提供队列监控和性能指标

通过 TypeScript SDK，TypeScript/JavaScript 开发者可以轻松地为任何 LLM 应用添加追踪和监控功能，支持 Node.js 和浏览器环境。
