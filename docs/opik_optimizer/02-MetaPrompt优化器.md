# MetaPrompt Optimizer 详解

## 算法原理

MetaPrompt Optimizer 是 Opik Optimizer 中最常用和最智能的优化算法，它的核心思想是**使用 LLM 本身作为优化引擎**，通过元推理来分析和改进提示词。

### 核心概念

**元推理（Meta-Reasoning）**：让模型"思考如何思考"，即让 LLM 分析自己的表现并提出改进建议。

```
传统方法：人工设计提示词 → 测试 → 调整 → 测试
MetaPrompt：初始提示词 → LLM 分析表现 → 生成改进建议 → 新提示词 → 循环
```

### 工作流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    MetaPrompt 优化流程                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ 1. 基线评估                                                    │
│    └─> 在数据集上测试当前提示词                                   │
│                                                                 │
│ 2. 历史上下文构建                                               │
│    ├─> 任务上下文（数据集示例）                                  │
│    ├─> 优化历史（之前的轮次）                                   │
│    └─> 成功模式（来自 Hall of Fame）                             │
│                                                                 │
│ 3. 候选生成                                                    │
│    └─> 调用 LLM 生成改进建议                                     │
│                                                                 │
│ 4. 候选评估                                                    │
│    └─> 并行评估所有候选提示词                                     │
│                                                                 │
│ 5. 最佳选择                                                    │
│    ├─> 选择当前轮次最佳候选                                       │
│    ├─> 更新 Hall of Fame                                         │
│    └─> 提取成功模式                                             │
│                                                                 │
│ 6. 收敛检查                                                    │
│    ├─> 改进幅度分析                                             │
│    └─> 早停决策                                                 │
│                                                                 │
│ 7. 重复或结束                                                  │
│    └─> 未收敛则返回步骤 2                                       │
└─────────────────────────────────────────────────────────────────┘
```

## 核心组件详解

### 1. Hall of Fame 模式挖掘

Hall of Fame 是 MetaPrompt Optimizer 的核心创新，它实现了**跨 trial 的知识积累**。

#### 作用机制

```python
class PromptHallOfFame:
    """
    Hall of Fame 实现元学习循环：
    1. 跟踪高分提示及其性能指标
    2. 分析成功案例，提取共同模式
    3. 将模式注入到新候选生成中
    4. 随时间学习什么是有效的提示策略
    """
```

#### 模式提取流程

```python
def extract_patterns(model, model_parameters, metric_name):
    """从 Hall of Fame 提取成功模式"""

    # 1. 选择前 N 个最佳提示
    top_prompts = get_top_prompts(hall_of_fame, n=5)

    # 2. 构建分析提示
    analysis_prompt = build_pattern_extraction_prompt(
        top_prompts=top_prompts,
        metric_name=metric_name
    )

    # 3. 调用 LLM 提取模式
    llm_response = call_llm(
        model=model,
        prompt=analysis_prompt,
        response_format="structured"
    )

    # 4. 解析和验证模式
    patterns = parse_patterns(llm_response)
    validated_patterns = validate_patterns(patterns)

    return validated_patterns
```

#### 模式类型

Hall of Fame 提取的模式包括：

1. **结构模式**
   ```
   例如：总是以"你是一个专业的 X"开始
   ```

2. **语义模式**
   ```
   例如：使用具体示例说明期望的输出格式
   ```

3. **策略模式**
   ```
   例如：分步骤思考比直接给出答案效果更好
   ```

4. **语言模式**
   ```
   例如：使用"请"、"感谢"等礼貌用语提升质量
   ```

#### 模式注入

```python
def inject_patterns(prompt_template, winning_patterns, injection_rate=0.6):
    """将成功模式注入到提示生成中"""

    if random.random() < injection_rate:
        # 选择要注入的模式
        selected_patterns = select_patterns(winning_patterns, k=random.randint(1, 3))

        # 构建模式引导
        pattern_guidance = format_pattern_guidance(selected_patterns)

        # 注入到提示模板
        enhanced_prompt = f"""
        {prompt_template}

        成功模式参考：
        {pattern_guidance}
        """

        return enhanced_prompt

    return prompt_template
```

### 2. 任务上下文构建

MetaPrompt Optimizer 动态构建丰富的任务上下文，帮助 LLM 理解优化目标。

#### 上下文组成

```python
def build_task_context(dataset, metric, num_examples=5):
    """构建任务上下文"""

    context = {
        "task_description": generate_task_description(dataset),
        "examples": select_examples(dataset, k=num_examples),
        "metric_definition": get_metric_definition(metric),
        "success_criteria": define_success_criteria(metric),
        "evaluation_method": describe_evaluation_method(metric)
    }

    return context
```

#### 少样本示例选择

```python
def select_diverse_examples(dataset, k=5):
    """选择多样化的示例"""

    # 计算所有示例的嵌入向量
    embeddings = compute_embeddings(dataset.items)

    # 使用 k-means 聚类
    clusters = kmeans(embeddings, k=k)

    # 从每个聚类选择中心点
    selected = [cluster.center for cluster in clusters]

    return selected
```

### 3. 历史上下文管理

MetaPrompt Optimizer 维护完整的优化历史，供 LLM 参考。

#### 历史记录结构

```python
class OptimizationRound:
    round_number: int
    prompt: ChatPrompt
    score: float
    improvement: float  # 相对于上一轮的改进
    selected_candidates: List[ChatPrompt]
    rejected_candidates: List[ChatPrompt]
    reasoning: str  # LLM 的推理过程
```

#### 历史摘要

```python
def summarize_history(rounds, max_rounds=5):
    """生成历史摘要"""

    recent_rounds = rounds[-max_rounds:]

    summary = {
        "progression": describe_score_progression(recent_rounds),
        "trends": identify_trends(recent_rounds),
        "plateaus": detect_plateaus(recent_rounds),
        "breakthroughs": identify_breakthroughs(recent_rounds)
    }

    return summary
```

### 4. 候选生成策略

MetaPrompt Optimizer 使用多种策略生成候选提示词。

#### 策略类型

**a) 渐进改进**
```python
def generate_gradual_improvements(current_prompt, feedback):
    """基于反馈的渐进改进"""

    improvement_prompt = f"""
    当前提示词：
    {current_prompt}

    性能反馈：
    {feedback}

    请提出 3 个具体的改进建议，每次改进一小步。
    """

    suggestions = call_llm(improvement_prompt)
    candidates = parse_suggestions(suggestions)

    return candidates
```

**b) 结构重组**
```python
def restructure_prompt(current_prompt):
    """尝试不同的结构组织"""

    structures = [
        "step_by_step",
        "bullet_points",
        "question_answer",
        "comparison_table",
        "example_based"
    ]

    candidates = []
    for structure in structures:
        restructured = restructure_by_structure(current_prompt, structure)
        candidates.append(restructured)

    return candidates
```

**c) 语义重写**
```python
def semantic_rewrite(current_prompt, style):
    """语义重写，保留意图改变表达"""

    rewrite_prompt = f"""
    请将以下提示词改写为 {style} 风格：

    原始提示词：
    {current_prompt}

    要求：
    1. 保持原意不变
    2. 调整语言风格为 {style}
    3. 提升表达效果
    """

    rewritten = call_llm(rewrite_prompt)
    return rewritten
```

### 5. 评估与选择

每个候选提示词都通过完整的评估流程。

#### 并行评估

```python
def evaluate_candidates_parallel(candidates, dataset, metric, n_threads=4):
    """并行评估候选提示词"""

    with ThreadPoolExecutor(max_workers=n_threads) as executor:
        futures = [
            executor.submit(evaluate_single_candidate, candidate, dataset, metric)
            for candidate in candidates
        ]

        results = [future.result() for future in futures]

    return results
```

#### 选择策略

```python
def select_best_candidate(candidates, scores):
    """选择最佳候选"""

    # 按分数排序
    ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)

    # 考虑多样性
    diverse_selection = ensure_diversity(ranked, diversity_threshold=0.3)

    # 选择最佳
    best = diverse_selection[0][0]

    return best
```

### 6. 综合轮次

定期进行综合轮次，合并顶级表现者的优点。

```python
def synthesis_round(top_prompts, synthesis_count=2):
    """综合轮次：融合顶级提示"""

    synthesis_prompt = f"""
    以下是表现最佳的 5 个提示词：

    {format_prompt_list(top_prompts)}

    请将它们的优点融合成 {synthesis_count} 个全新的提示词。
    每个提示词应该：
    1. 结合所有提示词的核心优势
    2. 避免冗余和矛盾
    3. 保持逻辑连贯
    4. 发挥协同效应
    """

    synthesized = call_llm(synthesis_prompt)
    return synthesized
```

## 配置参数

### 核心参数

| 参数 | 默认值 | 类型 | 说明 |
|------|--------|------|------|
| `prompts_per_round` | 4 | int | 每轮生成的候选数量 |
| `use_hall_of_fame` | True | bool | 启用 Hall of Fame 模式挖掘 |
| `hall_of_fame_size` | 10 | int | Hall of Fame 大小 |
| `pattern_extraction_interval` | 5 | int | 模式提取间隔（trial 数） |
| `pattern_injection_rate` | 0.6 | float | 模式注入概率 |
| `num_task_examples` | 5 | int | 任务上下文示例数 |
| `enable_synthesis_rounds` | True | bool | 启用综合轮次 |
| `synthesis_interval` | 3 | int | 综合轮次间隔 |
| `convergence_threshold` | 0.01 | float | 收敛阈值（改进百分比） |
| `max_trials` | 10 | int | 最大 trial 数 |
| `n_threads` | 4 | int | 并行评估线程数 |

### 高级参数

| 参数 | 默认值 | 类型 | 说明 |
|------|--------|------|------|
| `enable_context` | True | bool | 启用任务上下文 |
| `task_context_columns` | None | List[str] | 任务上下文列选择 |
| `max_context_tokens` | 2000 | int | 上下文最大 token 数 |
| `extract_metric_understanding` | True | bool | 提取指标理解 |
| `pretty_mode_prompt_history` | False | bool | 美化历史格式 |
| `top_prompts_per_round` | 2 | int | 每轮历史中包含的顶级提示数 |

### 参数调优指南

**1. 快速优化（低计算预算）**
```python
optimizer = MetaPromptOptimizer(
    max_trials=5,
    prompts_per_round=3,
    use_hall_of_fame=True,
    pattern_extraction_interval=3,
    n_threads=8
)
```

**2. 深度优化（充足计算预算）**
```python
optimizer = MetaPromptOptimizer(
    max_trials=20,
    prompts_per_round=5,
    use_hall_of_fame=True,
    hall_of_fame_size=15,
    pattern_extraction_interval=3,
    enable_synthesis_rounds=True,
    synthesis_interval=2,
    n_threads=8
)
```

**3. 保守优化（稳定提升）**
```python
optimizer = MetaPromptOptimizer(
    max_trials=10,
    prompts_per_round=4,
    use_hall_of_fame=True,
    pattern_injection_rate=0.7,  # 更高模式注入率
    convergence_threshold=0.005,  # 更严格收敛
    n_threads=4
)
```

## 收敛判断

### 收敛条件

```python
def check_convergence(history, threshold=0.01):
    """检查是否收敛"""

    if len(history) < 3:
        return False

    # 计算最近 3 轮的平均改进
    recent_improvements = [
        r.improvement for r in history[-3:]
    ]

    avg_improvement = sum(recent_improvements) / len(recent_improvements)

    # 检查是否低于阈值
    if avg_improvement < threshold:
        logger.info(f"收敛：平均改进 {avg_improvement:.2%} < 阈值 {threshold:.2%}")
        return True

    return False
```

### 早停策略

```python
def early_stopping(history, patience=3):
    """早停策略"""

    if len(history) < patience + 1:
        return False

    # 检查最近 patience 轮是否都没有改进
    recent_scores = [r.score for r in history[-(patience+1):]]

    if max(recent_scores[:-1]) >= recent_scores[-1]:
        logger.info(f"早停：最近 {patience} 轮无改进")
        return True

    return False
```

## 使用示例

### 基本用法

```python
from opik_optimizer import MetaPromptOptimizer, ChatPrompt, Dataset
from opik_optimizer.metrics import Hallucination

# 1. 准备数据
dataset = Dataset.from_json("qa_dataset.json")

# 2. 创建提示词
initial_prompt = ChatPrompt.from_messages([
    {"role": "system", "content": "你是一个有帮助的助手。"},
    {"role": "user", "content": "请回答问题：{question}"}
])

# 3. 创建优化器
optimizer = MetaPromptOptimizer(
    model="gpt-4",
    max_trials=10,
    prompts_per_round=4,
    use_hall_of_fame=True,
    pattern_extraction_interval=3
)

# 4. 执行优化
result = optimizer.optimize_prompt(
    prompt=initial_prompt,
    dataset=dataset,
    metric=Hallucination(),
    project_name="my_optimization"
)

# 5. 获取结果
print(f"最佳分数：{result.score:.3f}")
print(f"改进幅度：{result.score - result.initial_score:.3f}")
print(f"最佳提示词：{result.prompt}")

# 6. 应用到现有系统
optimized_prompt = result.prompt
model_kwargs = result.get_optimized_model_kwargs()
```

### 高级用法

```python
# 1. 自定义评估指标
def custom_metric(dataset_item, llm_output, task_span=None):
    # 计算自定义分数
    score = calculate_custom_score(dataset_item, llm_output)
    return ScoreResult(name="custom", value=score, category="quality")

# 2. 配置高级参数
optimizer = MetaPromptOptimizer(
    model="gpt-4",
    max_trials=15,
    prompts_per_round=5,
    use_hall_of_fame=True,
    hall_of_fame_size=12,
    pattern_extraction_interval=2,
    pattern_injection_rate=0.8,
    enable_synthesis_rounds=True,
    synthesis_interval=2,
    convergence_threshold=0.005,
    n_threads=8,
    task_context_columns=["input", "expected_output"],
    max_context_tokens=3000,
    extract_metric_understanding=True
)

# 3. 执行优化
result = optimizer.optimize_prompt(
    prompt=initial_prompt,
    dataset=dataset,
    metric=custom_metric,
    project_name="advanced_optimization",
    validation_dataset=validation_dataset,  # 验证集
    auto_continue=True  # 自动继续优化
)

# 4. 分析结果
print("\n=== 优化分析 ===")
print(f"总 trial 数：{len(result.history)}")
print(f"收敛轮次：{result.convergence_round}")
print(f"平均改进：{result.average_improvement:.3f}")
print(f"最佳轮次：{result.best_round}")
print(f"模式提取次数：{result.pattern_extraction_count}")

# 5. 查看历史
for round_data in result.history:
    print(f"\n轮次 {round_data.round_number}:")
    print(f"  分数：{round_data.score:.3f}")
    print(f"  改进：{round_data.improvement:.3f}")
    print(f"  候选数：{len(round_data.candidates)}")
```

### 链式优化

```python
# 第一阶段：结构优化
stage1_optimizer = MetaPromptOptimizer(
    model="gpt-4",
    max_trials=8,
    enable_synthesis_rounds=True
)
stage1_result = stage1_optimizer.optimize_prompt(
    prompt=initial_prompt,
    dataset=dataset,
    metric=metric
)

# 第二阶段：精细调优
stage2_optimizer = MetaPromptOptimizer(
    model="gpt-4",
    max_trials=8,
    use_hall_of_fame=True,
    pattern_extraction_interval=2
)
stage2_result = stage2_optimizer.optimize_prompt(
    prompt=stage1_result.prompt,  # 使用第一阶段结果
    dataset=dataset,
    metric=metric
)

# 组合结果
final_result = combine_optimization_results(
    [stage1_result, stage2_result],
    weights=[0.3, 0.7]
)
```

## 性能优化技巧

### 1. 并行配置

```python
# CPU 核心数检测
import os
cpu_count = os.cpu_count()

optimizer = MetaPromptOptimizer(
    n_threads=min(cpu_count, 8)  # 最多 8 线程
)
```

### 2. 批处理优化

```python
# 对于大数据集，使用采样
if len(dataset) > 1000:
    sampled_dataset = dataset.sample(n=1000, random_state=42)
    logger.info(f"使用采样数据集：{len(sampled_dataset)} 项")
```

### 3. 缓存利用

```python
# 启用评估缓存
optimizer = MetaPromptOptimizer(
    enable_cache=True,
    cache_size=1000
)
```

## 常见问题解答

### Q1: MetaPrompt 和其他优化器有什么区别？

**A**: MetaPrompt 使用 LLM 自身的推理能力来分析和改进提示词，更适合需要智能分析和创造性改进的任务。其他算法（如进化算法）更适合大规模探索。

### Q2: Hall of Fame 大小如何选择？

**A**:
- 小数据集（<100）：5-8
- 中等数据集（100-1000）：10-12
- 大数据集（>1000）：15-20

### Q3: 模式提取间隔如何设置？

**A**:
- 快速优化：每 2-3 trial 提取一次
- 标准优化：每 5 trial 提取一次
- 保守优化：每 8-10 trial 提取一次

### Q4: 如何判断是否收敛？

**A**: MetaPrompt Optimizer 自动检查：
- 最近 3 轮平均改进 < 阈值（默认 1%）
- 连续 N 轮无改进（默认 3 轮）

### Q5: 可以中断和恢复优化吗？

**A**: 是的，使用 `auto_continue=True` 参数可以中断后自动恢复，或手动保存结果后继续。

## 总结

MetaPrompt Optimizer 是 Opik Optimizer 中最智能和最常用的算法，它通过：

1. **Hall of Fame 模式挖掘**实现元学习
2. **任务上下文构建**提供丰富的优化线索
3. **历史上下文管理**利用优化历史
4. **多种生成策略**创造性地改进提示词
5. **智能收敛检测**避免过度优化

这使得它成为大多数提示词优化任务的最佳选择。

**优势**：
- 智能化：真正理解任务并提出改进建议
- 高效：较少的 trial 数即可获得显著改进
- 灵活：支持多种优化策略和配置
- 可靠：收敛机制保证稳定的结果

**适用场景**：
- 通用提示优化
- 需要创造性改进的任务
- 有明确评估指标的任务
- 计算资源有限的场景

**最佳实践**：
- 使用 Hall of Fame 模式挖掘
- 合理设置模式提取间隔
- 启用综合轮次防止收敛
- 配置合适的并行线程数

---

**相关文档**：
- [概览](./01-概览.md)
- [进化优化器](./03-进化优化器.md)
- [使用指南](./09-使用指南.md)
- [最佳实践](./11-最佳实践.md)
