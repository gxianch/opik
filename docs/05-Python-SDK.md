# Python SDK 深度实现解析

## SDK 概览

Python SDK 是 Opik 的核心客户端库，为 Python 开发者提供了简单易用的 API 来追踪、评估和优化 LLM 应用。

### 核心特性
- **零代码侵入**：通过装饰器模式自动追踪函数
- **异步处理**：高效的批量消息处理
- **丰富集成**：支持 50+ 框架和模型提供商
- **类型安全**：完整的类型注解支持
- **高性能**：智能批处理和缓存机制

## 整体架构

### 分层架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                    Layer 1: 公共 API                        │
│  opik.Opik, @opik.track, opik_context                      │
│  - 用户交互接口                                             │
│  - 输入验证                                                 │
│  - 上下文管理                                               │
└─────────────┬───────────────────────────┬───────────────────┘
              │ 观察性操作                 │ 资源管理操作
              │ (trace, span, feedback)   │ (dataset, experiment, prompt)
              │                           │
              ▼                           ▼
┌──────────────────────────────┐  ┌──────────────────────────┐
│  Layer 2: 消息处理层          │  │  API 对象客户端层        │
│  (观察性操作)                 │  │  (资源操作)               │
│                              │  │                          │
│  Streamer                    │  │  Dataset, Experiment,    │
│    ↓                         │  │  Prompt, Attachment      │
│  Queue                       │  │                          │
│    ↓                         │  │  - 状态管理              │
│  Consumers                   │  │  - 复杂业务逻辑          │
│    ↓                         │  │  - REST 调用封装         │
│  MessageProcessor            │  │                          │
│                              │  │  委托给 ↓                │
│  - 后台异步处理               │  └──────────────┬───────────┘
│  - 批处理                     │                 │
│  - 重试机制                   │                 │
│                              │                 │
│  委托给 ↓                    │                 │
└───────────────┬──────────────┘                 │
                │                                │
                └────────────────┬───────────────┘
                                 ▼
              ┌───────────────────────────────────────────────┐
              │       Layer 3: REST API 客户端               │
              │                                               │
              │  OpikApi (从 OpenAPI 自动生成)                │
              │  - HTTP 客户端                                │
              │  - 请求/响应序列化                            │
              │  - 连接池管理                                 │
              │                                               │
              └───────────────────────────────────────────────┘
```

## 核心组件实现

### 1. 客户端主类 (Opik)

```python
# api_objects/opik_client.py
class Opik:
    def __init__(
        self,
        project_name: Optional[str] = None,
        workspace: Optional[str] = None,
        host: Optional[str] = None,
        api_key: Optional[str] = None,
        _use_batching: bool = False,
    ) -> None:
        # 1. 配置解析：优先级 - 参数 > 环境变量 > 配置文件 > 默认值
        config_ = config.get_from_user_inputs(
            project_name=project_name,
            workspace=workspace,
            url_override=host,
            api_key=api_key,
        )

        # 2. 初始化 REST API 客户端
        self._rest_client = rest_api_client.OpikApi(
            api_key=config_.api_key,
            base_url=config_.url,
            workspace=config_.workspace,
        )

        # 3. 初始化消息处理器和流
        self._initialize_streamer(use_batching=_use_batching)

        # 4. 注册程序退出时的清理函数
        atexit.register(self.end, timeout=self._flush_timeout)

    def _initialize_streamer(self, use_batching: bool) -> None:
        """初始化消息处理器"""
        # 创建消息队列
        queue = queue.Queue()

        # 创建批处理器
        batch_preprocessor = batching_preprocessor.BatchingPreprocessor(
            max_batch_size=constants.TRACE_MAX_BATCH_SIZE,
            max_memory_bytes=constants.MAX_MEMORY_BYTES,
        )

        # 创建上传预处理器
        upload_preprocessor = upload_preprocessor.UploadPreprocessor()

        # 创建消息处理器
        message_processor = message_processing.DsStreamerMessageProcessor(
            rest_client=self._rest_client,
        )

        # 创建消费者
        queue_consumer = queue_consumer.QueueConsumer(
            queue=queue,
            message_processor=message_processor,
            number_of_consumers=constants.NUMBER_OF_CONSUMERS,
        )

        # 创建流处理器
        self._streamer = streamer.Streamer(
            queue=queue,
            batch_preprocessor=batch_preprocessor if use_batching else None,
            upload_preprocessor=upload_preprocessor,
            queue_consumer=queue_consumer,
        )

        # 启动消费者
        queue_consumer.start()

    # ==================== 追踪相关 API ====================

    def trace(
        self,
        id: Optional[str] = None,
        name: Optional[str] = None,
        start_time: Optional[datetime.datetime] = None,
        input: Optional[Dict[str, Any]] = None,
        output: Optional[Dict[str, Any]] = None,
        **kwargs: Any,
    ) -> trace.Trace:
        """创建追踪记录"""
        # 构建创建追踪消息
        create_trace_message = messages.CreateTraceMessage(
            trace_id=id or id_helpers.generate_id(),
            project_name=kwargs.get("project_name"),
            name=name,
            start_time=start_time or datetime_helpers.local_timestamp(),
            input=input,
            output=output,
            metadata=kwargs.get("metadata"),
            tags=kwargs.get("tags"),
            feedback_scores=kwargs.get("feedback_scores"),
        )

        # 发送消息到流处理器（非阻塞）
        self._streamer.put(create_trace_message)

        # 返回 Trace 对象（延迟创建）
        return trace.Trace(
            id=create_trace_message.trace_id,
            message_streamer=self._streamer,
        )

    def span(
        self,
        trace_id: str,
        name: Optional[str] = None,
        type: str = "general",
        start_time: Optional[datetime.datetime] = None,
        input: Optional[Dict[str, Any]] = None,
        output: Optional[Dict[str, Any]] = None,
        **kwargs: Any,
    ) -> span.Span:
        """创建跨度记录"""
        create_span_message = messages.CreateSpanMessage(
            span_id=id_helpers.generate_id(),
            trace_id=trace_id,
            parent_span_id=kwargs.get("parent_span_id"),
            name=name,
            span_type=type,
            start_time=start_time or datetime_helpers.local_timestamp(),
            input=input,
            output=output,
            metadata=kwargs.get("metadata"),
            tags=kwargs.get("tags"),
        )

        self._streamer.put(create_span_message)

        return span.Span(
            id=create_span_message.span_id,
            trace_id=trace_id,
            message_streamer=self._streamer,
        )

    # ==================== 资源管理 API ====================

    def create_dataset(
        self,
        name: str,
        description: Optional[str] = None,
    ) -> dataset.Dataset:
        """创建数据集"""
        dataset_ = dataset.Dataset(
            name=name,
            description=description,
            rest_client=self._rest_client,
        )
        return dataset_

    def get_dataset(self, name: str) -> dataset.Dataset:
        """获取数据集"""
        return self.create_dataset(name=name)

    def create_experiment(
        self,
        dataset_name: str,
        experiment_name: Optional[str] = None,
        experiment_config: Optional[Dict[str, Any]] = None,
        prompts: Optional[List[prompt.Prompt]] = None,
    ) -> experiment.Experiment:
        """创建实验"""
        # 创建实验
        experiment_ = experiment.Experiment(
            id=id_helpers.generate_id(),
            name=experiment_name,
            dataset_name=dataset_name,
            rest_client=self._rest_client,
        )

        return experiment_

    def end(self, timeout: Optional[float] = None) -> None:
        """结束客户端，刷新所有待处理消息"""
        self._streamer.flush(timeout=timeout)
```

### 2. 装饰器系统 (Tracker)

```python
# decorator/tracker.py
class OpikTrackDecorator(base_track_decorator.BaseTrackDecorator):
    """Opik 追踪装饰器"""

    def _start_span_inputs_preprocessor(
        self,
        func: Callable,
        track_options: arguments_helpers.TrackOptions,
        args: Tuple,
        kwargs: Dict[str, Any],
    ) -> arguments_helpers.StartSpanParameters:
        # 1. 提取输入参数
        if track_options.capture_input:
            input = inspect_helpers.extract_inputs(func, args, kwargs)
        else:
            input = None

        # 2. 忽略指定参数
        if input is not None and track_options.ignore_arguments is not None:
            for argument in track_options.ignore_arguments:
                input.pop(argument, None)

        # 3. 生成 span 名称
        if track_options.name is not None:
            name = track_options.name
        else:
            name = inspect_helpers.get_function_name(func)

        # 4. 创建 StartSpanParameters
        return arguments_helpers.StartSpanParameters(
            name=name,
            input=input,
            type=track_options.type,
            tags=track_options.tags,
            metadata=track_options.metadata,
            project_name=track_options.project_name,
        )

    def _end_span_outputs_preprocessor(
        self,
        func: Callable,
        track_options: arguments_helpers.TrackOptions,
        output: Any,
        exception: Optional[Exception] = None,
    ) -> arguments_helpers.EndSpanParameters:
        # 1. 提取输出
        if track_options.capture_output and output is not None:
            formatted_output = formatting_helpers.format_output(output)
        else:
            formatted_output = None

        # 2. 提取异常信息
        error_info = None
        if exception is not None:
            error_info = error_info_helpers.format_error_info(exception)

        return arguments_helpers.EndSpanParameters(
            output=formatted_output,
            error_info=error_info,
        )

# 公开的 track 装饰器
track_decorator = OpikTrackDecorator()

def track(
    name: Optional[str] = None,
    type: str = "general",
    tags: Optional[List[str]] = None,
    metadata: Optional[Dict[str, Any]] = None,
    capture_input: bool = True,
    capture_output: bool = True,
    ignore_arguments: Optional[List[str]] = None,
    project_name: Optional[str] = None,
) -> Callable:
    """追踪装饰器 - 用于自动追踪函数调用"""
    def decorator(func: Callable) -> Callable:
        # 1. 创建追踪选项
        track_options = arguments_helpers.TrackOptions(
            name=name,
            type=type,
            tags=tags,
            metadata=metadata,
            capture_input=capture_input,
            capture_output=capture_output,
            ignore_arguments=ignore_arguments,
            project_name=project_name,
        )

        # 2. 使用装饰器进行装饰
        decorated = track_decorator._decorate(func, track_options)

        # 3. 设置标记避免重复装饰
        decorated.opik_tracked = True

        return decorated

    return decorator
```

### 3. 消息处理系统 (Streamer)

```python
# message_processing/streamer.py
class Streamer:
    """消息流处理器"""

    def __init__(
        self,
        queue: queue.Queue,
        queue_consumer: queue_consumer.QueueConsumer,
        batch_preprocessor: Optional[batching_preprocessor.BatchingPreprocessor] = None,
        upload_preprocessor: Optional[upload_preprocessor.UploadPreprocessor] = None,
    ) -> None:
        self._lock = threading.RLock()
        self._message_queue = queue
        self._queue_consumer = queue_consumer
        self._batch_preprocessor = batch_preprocessor
        self._upload_preprocessor = upload_preprocessor

    def put(self, message: messages.BaseMessage) -> None:
        """添加消息到流处理器"""
        with self._lock:
            # 1. 附件预处理（MUST ALWAYS BE DONE FIRST）
            if self._upload_preprocessor is not None:
                message = self._upload_preprocessor.preprocess(message)
                if message is None:
                    return

            # 2. 批处理预处理
            if self._batch_preprocessor is not None:
                batch_message = self._batch_preprocessor.preprocess(message)
                if batch_message is not None:
                    self._message_queue.put(batch_message)
                return

            # 3. 直接入队
            self._message_queue.put(message)

    def flush(self, timeout: Optional[float] = None) -> bool:
        """刷新所有待处理消息"""
        with self._lock:
            # 1. 刷新批处理器
            if self._batch_preprocessor is not None:
                batch_message = self._batch_preprocessor.flush()
                if batch_message is not None:
                    self._message_queue.put(batch_message)

            # 2. 等待消息处理完成
            synchronization.wait_for_done(
                check_function=lambda: self._idle,
                timeout=timeout,
                sleep_time=0.1,
            )

            # 3. 刷新上传管理器
            if self._upload_preprocessor is not None:
                return self._upload_preprocessor.flush(timeout=timeout)

            return True

    @property
    def _idle(self) -> bool:
        """检查队列是否为空"""
        return self._message_queue.empty() and (
            self._batch_preprocessor is None or self._batch_preprocessor.is_empty()
        )
```

### 4. 批处理优化 (Batching)

```python
# message_processing/batching_preprocessor.py
class BatchingPreprocessor:
    """批处理预处理器"""

    def __init__(
        self,
        max_batch_size: int = constants.TRACE_MAX_BATCH_SIZE,
        max_memory_bytes: int = constants.MAX_MEMORY_BYTES,
    ) -> None:
        self.max_batch_size = max_batch_size
        self.max_memory_bytes = max_memory_bytes
        self._current_batch: Dict[Type[messages.BaseMessage], List[messages.BaseMessage]] = {}
        self._current_memory = 0

    def preprocess(self, message: messages.BaseMessage) -> Optional[messages.BatchMessage]:
        """预处理消息，可能返回批处理消息"""
        message_type = type(message)

        # 1. 如果批处理已满，创建批次
        if self._should_create_batch(message_type):
            batch_message = self._create_batch_message(message_type)
            if batch_message is not None:
                return batch_message

        # 2. 添加消息到当前批次
        self._add_to_batch(message)

        # 3. 如果达到触发条件，创建批次
        if self._should_flush():
            return self._create_batch_message(message_type)

        return None

    def flush(self) -> Optional[messages.BatchMessage]:
        """刷新当前批次"""
        if not self._current_batch:
            return None

        # 获取第一个批次类型
        message_type = next(iter(self._current_batch.keys()))
        return self._create_batch_message(message_type)

    def _should_create_batch(self, message_type: Type[messages.BaseMessage]) -> bool:
        """检查是否应该创建新批次"""
        # 检查当前批次是否已有消息
        if message_type not in self._current_batch:
            return False

        current_batch = self._current_batch[message_type]

        # 检查大小限制
        if len(current_batch) >= self.max_batch_size:
            return True

        # 检查内存限制
        if self._current_memory >= self.max_memory_bytes:
            return True

        return False

    def _should_flush(self) -> bool:
        """检查是否应该刷新批次"""
        # 如果没有批次，返回 False
        if not self._current_batch:
            return False

        # 检查总内存是否超过限制
        if self._current_memory >= self.max_memory_bytes:
            return True

        return False

    def _add_to_batch(self, message: messages.BaseMessage) -> None:
        """添加消息到批次"""
        message_type = type(message)

        if message_type not in self._current_batch:
            self._current_batch[message_type] = []

        # 计算消息大小
        message_size = self._estimate_message_size(message)

        # 添加消息
        self._current_batch[message_type].append(message)
        self._current_memory += message_size

    def _estimate_message_size(self, message: messages.BaseMessage) -> int:
        """估算消息大小"""
        try:
            data = message.dict()
            json_data = json.dumps(data, default=str)
            return len(json_data.encode('utf-8'))
        except Exception:
            # 如果序列化失败，返回估计值
            return 1024

    def _create_batch_message(
        self, message_type: Type[messages.BaseMessage]
    ) -> Optional[messages.BatchMessage]:
        """创建批次消息"""
        if message_type not in self._current_batch:
            return None

        batch = self._current_batch[message_type]
        if not batch:
            return None

        # 创建批次消息
        batch_message = messages.BatchMessage(
            batch=batch,
            batch_type=message_type,
        )

        # 重置当前批次
        self._current_batch[message_type] = []
        self._current_memory = 0

        return batch_message

    def is_empty(self) -> bool:
        """检查批次是否为空"""
        return not self._current_batch
```

## 数据模型

### 1. Trace 数据模型

```python
# api_objects/trace/trace_data.py
@dataclasses.dataclass
class TraceData:
    id: str = dataclasses.field(default_factory=id_helpers.generate_id)
    name: Optional[str] = None
    start_time: Optional[datetime.datetime] = dataclasses.field(
        default_factory=datetime_helpers.local_timestamp
    )
    end_time: Optional[datetime.datetime] = None
    metadata: Optional[Dict[str, Any]] = None
    input: Optional[Dict[str, Any]] = None
    output: Optional[Dict[str, Any]] = None
    tags: Optional[List[str]] = None
    feedback_scores: Optional[List[FeedbackScoreDict]] = None
    project_name: Optional[str] = None
    created_by: Optional[CreatedByType] = None
    error_info: Optional[ErrorInfoDict] = None
    thread_id: Optional[str] = None
    attachments: Optional[List[attachment.Attachment]] = None

    def create_child_span_data(self, **kwargs: Any) -> span.SpanData:
        """创建子跨度数据"""
        return span.SpanData(
            trace_id=self.id,
            parent_span_id=None,
            project_name=self.project_name,
            **kwargs
        )

    def to_create_message(self) -> messages.CreateTraceMessage:
        """转换为创建消息"""
        return messages.CreateTraceMessage(
            trace_id=self.id,
            project_name=self.project_name,
            name=self.name,
            start_time=self.start_time,
            end_time=self.end_time,
            input=self.input,
            output=self.output,
            metadata=self.metadata,
            tags=self.tags,
            feedback_scores=self.feedback_scores,
            created_by=self.created_by,
            error_info=self.error_info,
            thread_id=self.thread_id,
            attachments=self.attachments,
        )
```

### 2. Span 数据模型

```python
# api_objects/span/span_data.py
@dataclasses.dataclass
class SpanData:
    trace_id: str
    id: str = dataclasses.field(default_factory=id_helpers.generate_id)
    parent_span_id: Optional[str] = None
    name: Optional[str] = None
    type: SpanType = "general"
    start_time: Optional[datetime.datetime] = dataclasses.field(
        default_factory=datetime_helpers.local_timestamp
    )
    end_time: Optional[datetime.datetime] = None
    metadata: Optional[Dict[str, Any]] = None
    input: Optional[Dict[str, Any]] = None
    output: Optional[Dict[str, Any]] = None
    tags: Optional[List[str]] = None
    usage: Optional[Union[Dict[str, Any], llm_usage.OpikUsage]] = None
    feedback_scores: Optional[List[FeedbackScoreDict]] = None
    project_name: Optional[str] = None
    model: Optional[str] = None
    provider: Optional[Union[str, LLMProvider]] = None
    error_info: Optional[ErrorInfoDict] = None
    total_cost: Optional[float] = None
    attachments: Optional[List[attachment.Attachment]] = None

    def to_create_message(self) -> messages.CreateSpanMessage:
        """转换为创建消息"""
        return messages.CreateSpanMessage(
            span_id=self.id,
            trace_id=self.trace_id,
            parent_span_id=self.parent_span_id,
            name=self.name,
            span_type=self.type.value,
            start_time=self.start_time,
            end_time=self.end_time,
            input=self.input,
            output=self.output,
            metadata=self.metadata,
            tags=self.tags,
            usage=self.usage,
            feedback_scores=self.feedback_scores,
            model=self.model,
            provider=self.provider.value if isinstance(self.provider, LLMProvider) else self.provider,
            error_info=self.error_info,
            total_cost=self.total_cost,
            attachments=self.attachments,
        )
```

### 3. Dataset 数据模型

```python
# api_objects/dataset/dataset.py
class Dataset:
    def __init__(
        self,
        name: str,
        description: Optional[str],
        rest_client: rest_api_client.OpikApi,
    ) -> None:
        self._name = name
        self._description = description
        self._rest_client = rest_client
        self._id_to_hash: Dict[str, str] = {}
        self._hashes: Set[str] = set()

    @functools.cached_property
    def id(self) -> str:
        """获取数据集 ID"""
        dataset_fern = self._rest_client.datasets.get_dataset_by_identifier(
            dataset_name=self._name
        )
        return dataset_fern.id

    def insert(self, items: List[Dict[str, Any]]) -> None:
        """插入数据项"""
        # 1. 过滤重复项
        unique_items = self._filter_duplicate_items(items)

        # 2. 分批插入
        for batch in sequence_splitter.SequenceSplitter.split_into_batches(
            unique_items,
            max_length=constants.DATASET_ITEMS_MAX_BATCH_SIZE,
        ):
            self._insert_batch_with_retry(batch)

    def _filter_duplicate_items(self, items: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """过滤重复的数据项"""
        unique_items = []

        for item in items:
            # 计算哈希
            item_hash = self._compute_item_hash(item)

            # 检查是否重复
            if item_hash not in self._hashes:
                self._hashes.add(item_hash)
                unique_items.append(item)

        return unique_items

    def _insert_batch_with_retry(self, batch: List[Dict[str, Any]]) -> None:
        """批量插入数据项（带重试）"""
        def rest_callable():
            return self._rest_client.datasets.insert_dataset_items(
                dataset_id=self.id,
                items=batch
            )

        # 速率限制处理
        _ensure_rest_api_call_respecting_rate_limit(rest_callable)

    def get_items(self, limit: int = 1000) -> List[Dict[str, Any]]:
        """获取数据项"""
        response = self._rest_client.datasets.get_dataset_items(
            dataset_id=self.id,
            limit=limit,
        )

        return response.items

    def _compute_item_hash(self, item: Dict[str, Any]) -> str:
        """计算数据项哈希"""
        # 使用输入和期望输出计算哈希
        content = json.dumps(
            {
                "input": item.get("input"),
                "expected_output": item.get("expected_output"),
            },
            sort_keys=True,
            default=str,
        )
        return hashlib.sha256(content.encode()).hexdigest()
```

## 上下文管理

### 1. 线程安全上下文

```python
# context/opik_context.py
class OpikContext:
    """Opik 上下文管理"""

    def __init__(self) -> None:
        self._current_trace_data_context: contextvars.ContextVar[
            Optional[trace.TraceData]
        ] = contextvars.ContextVar("current_trace_data", default=None)

        default_span_stack: Tuple[span.SpanData, ...] = tuple()
        self._spans_data_stack_context: contextvars.ContextVar[
            Tuple[span.SpanData, ...]
        ] = contextvars.ContextVar("spans_data_stack", default=default_span_stack)

    def get_current_trace_data(self) -> Optional[trace.TraceData]:
        """获取当前追踪数据"""
        return self._current_trace_data_context.get()

    def set_current_trace_data(self, trace_data: trace.TraceData) -> None:
        """设置当前追踪数据"""
        self._current_trace_data_context.set(trace_data)

    def get_spans_data_stack(self) -> Tuple[span.SpanData, ...]:
        """获取跨度数据栈"""
        return self._spans_data_stack_context.get()

    def add_span_data(self, span_data: span.SpanData) -> None:
        """添加跨度数据到栈"""
        stack = self._spans_data_stack_context.get()
        self._spans_data_stack_context.set(stack + (span_data,))

    def pop_span_data(self) -> Optional[span.SpanData]:
        """从栈中弹出跨度数据"""
        if self.span_data_stack_empty():
            return None

        stack = self._spans_data_stack_context.get()
        self._spans_data_stack_context.set(stack[:-1])
        return stack[-1]

    def span_data_stack_empty(self) -> bool:
        """检查跨度数据栈是否为空"""
        return len(self._spans_data_stack_context.get()) == 0

# 全局上下文实例
opik_context = OpikContext()
```

### 2. 上下文管理器

```python
# context/context_manager.py
class tracked_function:
    """追踪函数上下文管理器"""

    def __init__(
        self,
        tracker: tracker.OpikTrackDecorator,
        track_options: arguments_helpers.TrackOptions,
    ) -> None:
        self.tracker = tracker
        self.track_options = track_options
        self._span_data: Optional[span.SpanData] = None

    def __enter__(self) -> span.SpanData:
        # 1. 获取当前追踪数据
        current_trace = opik_context.get_current_trace_data()

        # 2. 如果没有当前追踪，创建一个
        if current_trace is None:
            current_trace = trace.TraceData(
                name=self.track_options.name,
                project_name=self.track_options.project_name,
            )
            opik_context.set_current_trace_data(current_trace)

        # 3. 创建跨度数据
        self._span_data = span.SpanData(
            trace_id=current_trace.id,
            name=self.track_options.name,
            type=self.track_options.type,
            tags=self.track_options.tags,
            metadata=self.track_options.metadata,
            project_name=self.track_options.project_name,
        )

        # 4. 添加到栈
        opik_context.add_span_data(self._span_data)

        return self._span_data

    def __exit__(
        self,
        exc_type: Optional[Type[BaseException]],
        exc_val: Optional[BaseException],
        exc_tb: Optional[Any],
    ) -> None:
        # 1. 弹出跨度数据
        popped_span = opik_context.pop_span_data()

        if popped_span is None:
            return

        # 2. 设置结束时间
        popped_span.end_time = datetime_helpers.local_timestamp()

        # 3. 如果有异常，设置错误信息
        if exc_val is not None:
            popped_span.error_info = error_info_helpers.format_error_info(exc_val)

        # 4. 发送跨度消息
        create_span_message = popped_span.to_create_message()
        self.tracker._streamer.put(create_span_message)

        # 5. 如果是根跨度，创建追踪消息
        if opik_context.span_data_stack_empty():
            trace_data = opik_context.get_current_trace_data()
            if trace_data is not None:
                trace_data.end_time = popped_span.end_time
                create_trace_message = trace_data.to_create_message()
                self.tracker._streamer.put(create_trace_message)
```

## 使用示例

### 1. 基本追踪

```python
import opik

# 配置客户端
client = opik.Opik(project_name="my_project")

# 使用装饰器追踪
@opik.track(name="my_llm_function", tags=["llm", "inference"])
def my_llm_function(prompt: str) -> str:
    # 这里调用 LLM API
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

# 调用函数，自动追踪
result = my_llm_function("What is the capital of France?")
```

### 2. 手动追踪

```python
import opik

client = opik.Opik(project_name="my_project")

# 手动创建追踪
with client.trace(name="my_operation") as trace_span:
    trace_span.input = {"query": "test"}

    # 执行操作
    result = some_operation()

    trace_span.output = {"result": result}
```

### 3. 创建实验

```python
import opik

client = opik.Opik(project_name="my_project")

# 创建数据集
dataset = client.create_dataset(
    name="my_dataset",
    description="My test dataset"
)

# 添加数据
dataset.insert([
    {
        "input": {"question": "What is 2+2?"},
        "expected_output": "4"
    },
    {
        "input": {"question": "What is the capital of France?"},
        "expected_output": "Paris"
    }
])

# 创建实验
experiment = client.create_experiment(
    dataset_name="my_dataset",
    experiment_name="my_experiment"
)

# 添加实验项
experiment.insert([
    opik.ExperimentItemReferences(
        dataset_item_id="item_1",
        trace_id="trace_1"
    ),
    opik.ExperimentItemReferences(
        dataset_item_id="item_2",
        trace_id="trace_2"
    )
])
```

### 4. 异步使用

```python
import asyncio
import opik

async def async_llm_call(prompt: str) -> str:
    """异步 LLM 调用"""
    response = await openai.ChatCompletion.acreate(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

# 使用装饰器追踪异步函数
@opik.track(name="async_llm_function")
async def my_async_function(prompt: str) -> str:
    result = await async_llm_call(prompt)
    return result

# 运行异步代码
async def main():
    result = await my_async_function("Hello, world!")
    print(result)

# 运行
asyncio.run(main())
```

## 性能优化

### 1. 批处理配置

```python
import opik

# 启用批处理以提高性能
client = opik.Opik(
    project_name="my_project",
    _use_batching=True
)

# 配置批处理参数
# - 最大批次大小：100 条消息
# - 最大内存使用：50 MB
# - 自动刷新间隔：1 秒
```

### 2. 缓存配置

```python
# 缓存数据集查询结果
dataset = client.get_dataset("my_dataset")
# 第一次调用会查询 API
items1 = dataset.get_items(limit=100)

# 第二次调用会使用缓存（如果支持）
items2 = dataset.get_items(limit=100)
```

### 3. 速率限制处理

```python
import time

# 速率限制处理由 SDK 自动处理
# 当遇到 429 状态码时，SDK 会自动重试
@opik.track
def my_function():
    # 如果触发速率限制，会自动等待后重试
    result = some_api_call()
    return result
```

## 最佳实践

### 1. 项目配置

```python
# 1. 使用环境变量配置
import os
os.environ["OPIK_PROJECT_NAME"] = "my_project"
os.environ["OPIK_WORKSPACE"] = "my_workspace"
os.environ["OPIK_HOST"] = "http://localhost:8080"

client = opik.Opik()

# 2. 或使用配置文件
# ~/.opik/config.json
{
    "project_name": "my_project",
    "workspace": "my_workspace",
    "host": "http://localhost:8080"
}

# 3. 或使用代码配置
client = opik.Opik(
    project_name="my_project",
    workspace="my_workspace",
    host="http://localhost:8080",
    api_key="your_api_key"
)
```

### 2. 异常处理

```python
@opik.track
def my_function():
    try:
        # 可能会失败的操作
        result = risky_operation()
        return result
    except Exception as e:
        # 异常会自动被捕获并记录到追踪中
        raise
```

### 3. 资源清理

```python
import opik

client = opik.Opik(project_name="my_project")

try:
    # 使用 SDK
    result = some_operation()
finally:
    # 确保刷新所有待处理消息
    client.end(timeout=10.0)
```

### 4. 性能调优

```python
# 1. 使用批处理
client = opik.Opik(_use_batching=True)

# 2. 减少不必要的元数据
@opik.track(
    tags=["important"],
    metadata={"key": "value"}  # 只记录必要的元数据
)
def efficient_function():
    pass

# 3. 过滤敏感数据
@opik.track(
    ignore_arguments=["password", "api_key"]
)
def secure_function(password: str, api_key: str):
    pass
```

## 集成示例

### 1. OpenAI 集成

```python
import openai
import opik

client = opik.Opik(project_name="my_project")

# 追踪 OpenAI 调用
@opik.track(name="openai_chat", tags=["openai", "chat"])
def chat_with_openai(prompt: str) -> str:
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}],
        # 这些参数会被自动追踪
        temperature=0.7,
        max_tokens=100
    )
    return response.choices[0].message.content
```

### 2. LangChain 集成

```python
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
import opik

client = opik.Opik(project_name="my_project")

llm = OpenAI()
prompt = PromptTemplate.from_template("Tell me a joke about {topic}")
chain = LLMChain(llm=llm, prompt=prompt)

# 追踪 LangChain 链
@opik.track(name="langchain_chain", tags=["langchain"])
def run_chain(topic: str) -> str:
    return chain.run(topic=topic)
```

### 3. 自定义指标评估

```python
from opik.evaluation import BaseMetric

class CustomMetric(BaseMetric):
    def score(self, input: str, output: str, **kwargs) -> float:
        # 自定义评估逻辑
        # 返回 0.0 到 1.0 之间的分数
        return evaluate_custom_metric(input, output)

# 在实验中使用自定义指标
@opik.track
def evaluate_with_custom_metric():
    dataset = client.get_dataset("my_dataset")

    # 使用自定义指标评估
    results = opik.evaluation.evaluate(
        dataset=dataset,
        scoring_metrics=[CustomMetric(name="custom_metric")],
        task=my_task_function
    )

    return results
```

## 总结

Python SDK 是 Opik 的核心客户端库，具有以下特点：

1. **简洁的 API**：装饰器模式实现零代码侵入的追踪
2. **高性能**：异步批处理、智能缓存、连接池
3. **类型安全**：完整的类型注解支持
4. **丰富的集成**：支持主流 LLM 框架和模型
5. **灵活的配置**：多种配置方式，支持自定义
6. **线程安全**：使用 contextvars 实现线程/异步安全
7. **错误处理**：完善的异常处理和重试机制

通过 Python SDK，开发者可以轻松地为任何 Python LLM 应用添加追踪、评估和优化功能，无需修改现有代码，实现真正的无侵入性集成。
