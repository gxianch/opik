# Opik 学习文档索引

本文档集合提供了 Opik 项目的全面学习指南，涵盖从项目概览到深入实现的各个方面。

## 📚 文档列表

### 1. [项目概览](./01-项目概览.md)
了解 Opik 的核心价值、功能特性、适用场景和技术亮点。

**主要内容：**
- Opik 是什么
- 核心功能特性
- 技术架构亮点
- 部署方式
- 适用场景

### 2. [整体架构](./02-整体架构.md)
深入理解 Opik 的微服务架构设计、各组件职责和数据流。

**主要内容：**
- 微服务架构设计
- 核心组件详解
- 数据存储架构
- 消息处理架构
- 安全架构

### 3. [后端实现](./03-后端实现.md)
Java 后端服务的核心实现原理、架构设计和关键技术。

**主要内容：**
- Dropwizard 框架应用
- Guice 依赖注入
- JDBI 数据库访问
- 缓存和消息队列
- 监控和健康检查

### 4. [前端实现](./04-前端实现.md)
React + TypeScript 前端的技术栈、架构设计和核心组件。

**主要内容：**
- React 18 + TypeScript
- TanStack Router
- 状态管理（Zustand + TanStack Query）
- UI 组件设计
- 性能优化

### 5. [Python SDK](./05-Python-SDK.md)
Python SDK 的架构设计、实现原理和使用方法。

**主要内容：**
- 分层架构设计
- 装饰器系统
- 消息处理系统
- 批处理优化
- 上下文管理

### 6. [TypeScript SDK](./06-TypeScript-SDK.md)
TypeScript SDK 的设计理念、核心特性和使用示例。

**主要内容：**
- 事件驱动架构
- 装饰器实现
- 批处理队列
- API 对象设计
- 异步处理

### 7. [核心功能模块](./07-核心功能模块.md)
Opik 核心功能的深度解析，包括追踪、评估、优化等。

**主要内容：**
- 追踪系统架构
- LLM-as-a-Judge 评估体系
- 提示优化算法
- 守护栏系统
- 数据流设计

### 8. [部署指南](./08-部署指南.md)
各种部署场景的详细指南，从本地开发到生产环境。

**主要内容：**
- Docker Compose 部署
- Kubernetes + Helm 部署
- 云平台部署（AWS/GCP/Azure）
- 运维管理
- 性能优化

### 9. [开发指南](./09-开发指南.md)
Opik 项目开发的工作流程、代码规范和最佳实践。

**主要内容：**
- 开发环境搭建
- 代码规范
- Git 工作流
- 测试策略
- 核心开发任务

### 10. [集成与扩展](./10-集成与扩展.md)
如何与第三方服务集成以及扩展 Opik 功能。

**主要内容：**
- LLM 提供商集成
- 框架集成
- 监控集成
- 自定义扩展
- 插件系统

## 🎯 学习路径

### 快速入门（1-2 天）
1. 阅读 [项目概览](./01-项目概览.md)
2. 浏览 [整体架构](./02-整体架构.md)
3. 根据需求选择部署方式（[部署指南](./08-部署指南.md)）

### 深入理解（1 周）
1. 阅读 [Python SDK](./05-Python-SDK.md) 或 [TypeScript SDK](./06-TypeScript-SDK.md)
2. 了解 [核心功能模块](./07-核心功能模块.md)
3. 开始 [开发指南](./09-开发指南.md) 中的实践

### 全面掌握（2-3 周）
1. 完整阅读所有文档
2. 运行示例代码
3. 尝试集成第三方服务
4. 参与开源贡献

## 🔍 技术栈总结

| 组件 | 技术栈 |
|------|--------|
| 后端 | Java 17 + Dropwizard + MySQL + ClickHouse |
| 前端 | React 18 + TypeScript + Vite + TailwindCSS |
| Python SDK | Python 3.11 + httpx + asyncio |
| TypeScript SDK | TypeScript + Axios + AsyncLocalStorage |
| 优化器 | Python + PyTorch + Transformers |
| 守护栏 | Python + PyTorch + spaCy |
| 部署 | Docker + Kubernetes + Helm |

## 💡 关键特性

1. **零代码侵入追踪**：通过装饰器模式自动追踪 LLM 调用
2. **LLM-as-a-Judge**：强大的评估指标体系
3. **多算法优化**：MetaPrompt、进化、贝叶斯等优化算法
4. **生产就绪**：支持大规模部署和监控
5. **丰富集成**：50+ 框架和模型提供商支持

## 🚀 快速开始

### 本地开发环境
```bash
# 克隆仓库
git clone https://github.com/comet-ml/opik.git
cd opik

# 启动开发环境
./scripts/dev-runner.sh

# 访问界面
open http://localhost:5173
```

### Python SDK 使用
```python
import opik

# 配置
client = opik.Opik(project_name="my_project")

# 使用装饰器追踪
@opik.track(name="my_llm_function")
def my_llm_function(prompt: str):
    # 调用 LLM
    return "response"

# 调用函数
result = my_llm_function("Hello, Opik!")
```

## 📖 相关资源

- [Opik 官方网站](https://www.comet.com/site/products/opik/)
- [GitHub 仓库](https://github.com/comet-ml/opik)
- [官方文档](https://www.comet.com/docs/opik/)
- [社区论坛](https://chat.comet.com)

## 🤝 贡献指南

欢迎贡献！请阅读 [CONTRIBUTING.md](../CONTRIBUTING.md) 了解详细信息。

## 📝 更新日志

详细的更新日志请查看 [CHANGELOG.md](../CHANGELOG.md)。

## 📄 许可证

本项目采用 Apache 2.0 许可证，详见 [LICENSE](../LICENSE)。

---

**祝您学习愉快！** 🎉
