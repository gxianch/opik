# Opik Optimizer 详解：GEPA Optimizer（遗传算法与Pareto优化）

## 目录
- [概述](#概述)
- [核心算法原理](#核心算法原理)
  - [遗传算法与Pareto优化的融合](#遗传算法与pareto优化的融合)
  - [多目标优化实现策略](#多目标优化实现策略)
  - [非支配排序算法](#非支配排序算法)
- [关键组件](#关键组件)
  - [遗传算法组件](#遗传算法组件)
  - [Pareto前沿管理](#pareto前沿管理)
  - [多目标评估器](#多目标评估器)
  - [适应度计算](#适应度计算)
- [代码实现](#代码实现)
  - [核心类与接口](#核心类与接口)
  - [关键方法与算法流程](#关键方法与算法流程)
  - [候选选择策略](#候选选择策略)
- [工作流程](#工作流程)
  - [种群初始化](#种群初始化)
  - [多目标评估](#多目标评估)
  - [Pareto前沿更新](#pareto前沿更新)
  - [遗传操作](#遗传操作)
- [配置参数](#配置参数)
  - [核心参数](#核心参数)
  - [高级配置](#高级配置)
  - [基准配置](#基准配置)
- [使用示例](#使用示例)
  - [基本用法](#基本用法)
  - [多指标优化](#多指标优化)
  - [高级配置](#高级配置)
- [与其他优化器对比](#与其他优化器对比)
  - [多目标vs单目标优化](#多目标vs单目标优化)
  - [Pareto最优解的概念](#pareto最优解的概念)
  - [遗传算法vs其他策略](#遗传算法vs其他策略)
- [性能优化](#性能优化)
  - [计算资源优化](#计算资源优化)
  - [收敛优化](#收敛优化)
  - [质量保证](#质量保证)
- [最佳实践](#最佳实践)
  - [参数调优](#参数调优)
  - [性能优化技巧](#性能优化技巧)
  - [常见问题](#常见问题)
- [技术优势与局限](#技术优势与局限)

---

## 概述

GEPA（Genetic Algorithm with Pareto Optimization）优化器是 Opik Optimizer 中的高级多目标优化算法，它巧妙地结合了**遗传算法的进化机制**与**Pareto最优解理论**，实现对提示词的多目标优化。

### 核心特性

1. **多目标优化**：同时优化多个评估指标，寻找平衡点
2. **Pareto前沿维护**：记录和更新非支配解集合
3. **遗传算法驱动**：全局搜索能力与自然进化机制
4. **智能变异**：LLM驱动的语义变异策略
5. **并行评估**：多线程批量评估提升效率

### 适用场景

- **多指标权衡任务**：需要平衡准确性、简洁性、一致性等多个指标
- **复杂提示词优化**：大规模搜索空间的全局优化
- **多解方案需求**：需要提供多个可选解的场景
- **探索与利用平衡**：需要在探索新方案和利用已知优解间平衡

---

## 核心算法原理

### 遗传算法与Pareto优化的融合

GEPA 的核心创新在于将遗传算法的全局搜索能力与 Pareto 多目标优化相结合：

```python
# GEPA 优化器的核心工作流程
def optimize_prompt(self, prompt, dataset, metric, max_trials=10, **kwargs):
    # 1. 初始化种群
    seed_candidate = {"system_prompt": seed_prompt_text}

    # 2. 创建适配器
    adapter = OpikGEPAAdapter(...)

    # 3. 执行多目标优化
    gepa_result = gepa.optimize(
        seed_candidate=seed_candidate,
        trainset=train_insts,
        valset=val_insts,
        adapter=adapter,
        candidate_selection_strategy="pareto",  # 关键：Pareto 选择策略
        max_trials=max_trials,
        **kwargs
    )
```

**融合优势**：

| 方面 | 遗传算法 | Pareto优化 | GEPA 融合 |
|------|----------|------------|-----------|
| **搜索能力** | 全局搜索 | 多目标平衡 | 全局多目标搜索 |
| **解的质量** | 单目标最优 | 多目标权衡 | 多目标帕累托最优 |
| **多样性** | 保持种群多样性 | 维护前沿多样性 | 多样性帕累托前沿 |
| **计算效率** | 并行评估 | 智能筛选 | 并行帕累托评估 |

### 多目标优化实现策略

GEPA 通过以下机制实现多目标优化：

#### a) 多目标评估机制

```python
# 在 adapter.py 中的多目标评估实现
def evaluate(self, batch, candidate, capture_traces=False):
    # 提取系统提示文本
    system_text = _extract_system_text(candidate, self._system_fallback)
    prompt_variant = _apply_system_text(self._base_prompt, system_text)

    # 针对批次评估候选方案
    for inst in batch:
        # 执行 LLM 调用
        raw_output = agent.invoke(messages).strip()

        # 多维度评估
        metric_result = self._metric(dataset_item, raw_output)
        score = float(metric_result.value)  # 提取评分

        # 收集轨迹信息
        if trajectories is not None:
            trajectories.append({
                "input": dataset_item,
                "output": raw_output,
                "score": score,
            })

    return EvaluationBatch(outputs=outputs, scores=scores, trajectories=trajectories)
```

#### b) Pareto 前沿维护

GEPA 维护一个动态的 Pareto 前沿，记录非支配解：

```python
# 报告系统中的 Pareto 前沿更新机制
def _format_pareto_note(note: str) -> str:
    try:
        data = json.loads(note)
    except json.JSONDecodeError:
        return note

    if isinstance(data, dict):
        parts = []

        # 解析新分数
        new_scores = data.get("new_scores") or data.get("scores")
        if isinstance(new_scores, list):
            formatted_scores = ", ".join(f"{float(score):.3f}" for score in new_scores)
            parts.append(f"scores=[{formatted_scores}]")

        # 解析 Pareto 前沿大小
        pareto_front = data.get("pareto_front")
        if isinstance(pareto_front, dict):
            parts.append(f"front_size={len(pareto_front)}")

        return ", ".join(parts)
```

**Pareto 前沿概念**：

```
目标空间（准确性 vs 简洁性）

解 A: (0.9, 0.8)  ●← Pareto 前沿
解 B: (0.8, 0.9)  ●← Pareto 前沿
解 C: (0.7, 0.7)  ●← 被支配解

解 A 和解 B 互不支配，构成 Pareto 前沿
解 C 被至少一个解支配（非支配解）
```

#### c) 多目标适应度计算

```python
def multi_objective_fitness(scores, weights=None):
    """
    多目标适应度函数
    """
    if weights is None:
        weights = [1.0 / len(scores)] * len(scores)

    # 加权组合多个目标
    weighted_score = sum(score * weight for score, weight in zip(scores, weights))

    # 考虑其他因素（如长度、多样性）
    final_fitness = weighted_score

    return final_fitness
```

### 非支配排序算法

虽然 GEPA 依赖外部 gepa 库实现非支配排序，但其基本思想如下：

```python
# 伪代码：非支配排序概念实现
def non_dominated_sort(population):
    """
    将种群按照 Pareto 支配关系分层
    """
    fronts = [[]]  # 第一层前沿
    domination_count = [0] * len(population)  # 记录每个个体被多少个体支配
    dominated_solutions = [[] for _ in range(len(population))]  # 记录每个个体支配的解

    for i in range(len(population)):
        for j in range(len(population)):
            if i != j:
                if dominates(population[i], population[j]):
                    dominated_solutions[i].append(j)
                elif dominates(population[j], population[i]):
                    domination_count[i] += 1

        # 没有个体支配的解属于第一层前沿
        if domination_count[i] == 0:
            fronts[0].append(i)

    # 构建后续前沿
    current_front = 0
    while fronts[current_front]:
        next_front = []
        for i in fronts[current_front]:
            for j in dominated_solutions[i]:
                domination_count[j] -= 1
                if domination_count[j] == 0:
                    next_front.append(j)
        fronts.append(next_front)
        current_front += 1

    return fronts[:-1] if fronts[-1] == [] else fronts
```

**支配关系定义**：

```python
def dominates(solution1, solution2):
    """
    解1支配解2的条件：
    1. solution1在所有目标上不劣于solution2
    2. solution1至少在一个目标上优于solution2
    """
    at_least_one_better = False
    for obj1, obj2 in zip(solution1.objectives, solution2.objectives):
        if obj1 < obj2:  # 假设最小化
            return False  # solution1在此目标上劣于solution2
        elif obj1 > obj2:
            at_least_one_better = True

    return at_least_one_better
```

---

## 关键组件

### 遗传算法组件

#### a) 种群初始化

```python
# GEPA 种群初始化流程
def initialize_population():
    # 1. 保留原始种子提示词
    seed_candidate = {"system_prompt": seed_prompt_text}

    # 2. 构建训练和验证数据集
    train_insts = build_data_insts(train_items, input_key, output_key)
    val_insts = build_data_insts(val_items, input_key, output_key)

    # 3. 创建适配器
    adapter = OpikGEPAAdapter(...)

    # 4. 准备优化参数
    kwargs_gepa = {
        "seed_candidate": seed_candidate,
        "trainset": train_insts,
        "valset": val_insts,
        "adapter": adapter,
        "max_trials": max_trials,
        # ... 其他参数
    }

    return kwargs_gepa
```

#### b) 选择策略

GEPA 支持多种候选选择策略：

```python
# 支持的选择策略
candidate_selection_strategy="pareto"  # Pareto 最优选择
# 其他可能的策略：
# - "best": 选择最佳适应度
# - "diversity": 选择多样性最高的
# - "random": 随机选择
```

**锦标赛选择**：

```python
def tournament_selection(population, fitness_scores, tournament_size=4):
    """
    锦标赛选择
    """
    # 随机选择参赛者
    tournament_indices = random.sample(range(len(population)), tournament_size)

    # 选择最佳者
    best_index = max(tournament_indices, key=lambda i: fitness_scores[i])

    return population[best_index], best_index
```

#### c) 交叉与变异

**LLM 驱动的智能交叉**：

```python
def llm_driven_crossover(parent1, parent2, model):
    """
    LLM 驱动的智能交叉
    """
    crossover_prompt = f"""
    请将以下两个提示词智能混合，创建一个新的提示词：

    父代 1：{parent1}
    父代 2：{parent2}

    要求：
    1. 结合两个父代的优点
    2. 保持逻辑连贯
    3. 避免冗余和矛盾

    返回混合后的提示词：
    """

    response = call_llm(model=model, prompt=crossover_prompt)
    return parse_response(response)
```

**语义变异**：

```python
def semantic_mutation(prompt, model, mutation_rate=0.2):
    """
    语义变异：使用 LLM 进行智能重写
    """
    strategies = [
        "rephrase",      # 释义
        "simplify",      # 简化
        "elaborate",     # 详细阐述
        "restructure",   # 重构
        "focus",         # 聚焦
        "increase_complexity"  # 增加复杂性
    ]

    strategy = random.choice(strategies)

    mutation_prompt = f"""
    请将以下提示词进行 "{strategy}" 变异：

    原始提示词：
    {prompt}

    要求：
    1. 保持原意不变
    2. 采用 {strategy} 风格
    3. 提升表达效果

    返回变异后的提示词：
    """

    response = call_llm(model=model, prompt=mutation_prompt)
    return parse_response(response)
```

### Pareto前沿管理

#### a) 前沿更新机制

```python
# 在报告系统中的前沿更新跟踪
class RichGEPAOptimizerLogger:
    def log(self, message: str):
        # 检测 Pareto 前沿更新消息
        if "New valset pareto front scores" in first:
            note = first.split(":", 1)[-1].strip()
            formatted_note = _format_pareto_note(note)
            console.print(f"│   Pareto front scores updated: {formatted_note}", style="cyan")

        elif "Updated valset pareto front programs" in first:
            console.print("│   Pareto front programs updated", style="cyan")

        elif "New program is on the linear pareto front" in first:
            console.print("│   Candidate added to Pareto front", style="cyan")
```

#### b) 前沿维护策略

```python
def update_pareto_front(candidates, scores, validation_scores):
    """
    维护 Pareto 前沿
    """
    pareto_front = []

    for i, (candidate, score, val_score) in enumerate(zip(candidates, scores, validation_scores)):
        is_dominated = False

        # 检查是否被现有前沿解支配
        for front_candidate, front_score, front_val_score in pareto_front:
            if dominates((front_score, front_val_score), (score, val_score)):
                is_dominated = True
                break
            elif dominates((score, val_score), (front_score, front_val_score)):
                # 当前解支配前沿中的解，移除被支配的解
                pareto_front.remove((front_candidate, front_score, front_val_score))

        if not is_dominated:
            pareto_front.append((candidate, score, val_score))

    return pareto_front
```

### 多目标评估器

#### a) 评估批处理

```python
class OpikGEPAAdapter(GEPAAdapter[OpikDataInst, dict[str, Any], dict[str, Any]]):
    def __init__(self, base_prompt, optimizer, metric, system_fallback, dataset, experiment_config, validation_dataset):
        # 预计算数据集项 ID 集合以实现快速查找
        self._train_item_ids = {
            str(item.get("id")) for item in dataset.get_items() if item.get("id")
        }
        self._val_item_ids = set()
        if validation_dataset is not None:
            self._val_item_ids = {
                str(item.get("id"))
                for item in validation_dataset.get_items()
                if item.get("id")
            }
```

#### b) 轨迹捕获

```python
def evaluate(self, batch, candidate, capture_traces=False):
    # ... 评估逻辑

    trajectories = [] if capture_traces else None

    for inst in batch:
        # ... 执行评估
        if trajectories is not None:
            trajectories.append({
                "input": dataset_item,
                "output": raw_output,
                "score": score,
            })

    return EvaluationBatch(
        outputs=outputs,
        scores=scores,
        trajectories=trajectories,
    )
```

### 适应度计算

#### a) 适应度评估流程

```python
def _evaluate_prompt_logged(self, prompt, dataset, metric, return_result=False):
    """
    执行带日志记录的适应度评估
    """
    # 创建 LLM 任务
    def llm_task(dataset_item):
        messages = prompt.get_messages(dataset_item)
        raw = agent.invoke(messages)
        return {"llm_output": raw.strip()}

    # 评估并返回结果
    if return_result:
        score, eval_result = task_evaluator.evaluate_with_result(...)
        return score, eval_result
    else:
        score = task_evaluator.evaluate(...)
        return score
```

#### b) 自适应变异率

```python
def get_adaptive_mutation_rate(population, current_rate):
    """
    根据种群多样性调整变异率
    """
    diversity = calculate_population_diversity(population)

    if diversity < LOW_DIVERSITY_THRESHOLD:
        # 低多样性 -> 增加变异率
        adjusted_rate = min(current_rate * 1.5, MAX_MUTATION_RATE)
    elif improvement_rate < LOW_IMPROVEMENT_THRESHOLD:
        # 低改进率 -> 适度增加变异率
        adjusted_rate = current_rate * 1.2
    else:
        # 正常 -> 保持或略微减少
        adjusted_rate = current_rate * 0.9

    return adjusted_rate
```

---

## 代码实现

### 核心类与接口

#### a) GepaOptimizer 类

```python
class GepaOptimizer(BaseOptimizer):
    """
    GEPA (Genetic-Pareto) 优化器

    结合遗传算法与 Pareto 优化的多目标提示词优化器
    """

    def __init__(self, model="gpt-4o", model_parameters=None, n_threads=6, verbose=1, seed=42, name=None):
        # 验证模型参数
        if model is None or not isinstance(model, str) or not model.strip():
            raise ValueError("模型参数无效")

        # 初始化基类
        super().__init__(
            model=model,
            verbose=verbose,
            seed=seed,
            model_parameters=model_parameters,
            name=name,
        )

        self.n_threads = n_threads
        self._gepa_live_metric_calls = 0
        self._adapter = None
```

#### b) OpikGEPAAdapter 适配器

```python
class OpikGEPAAdapter(GEPAAdapter[OpikDataInst, dict[str, Any], dict[str, Any]]):
    """
    最小 GEPA 适配器，通过 Opik 的指标路由评估
    """

    def __init__(self, base_prompt, optimizer, metric, system_fallback, dataset, experiment_config, validation_dataset=None):
        self._base_prompt = base_prompt
        self._optimizer = optimizer
        self._metric = metric
        self._system_fallback = system_fallback
        self._dataset = dataset
        self._validation_dataset = validation_dataset
        self._experiment_config = experiment_config

        # 预计算数据集项 ID 集合
        self._train_item_ids = self._build_item_id_set(dataset)
        self._val_item_ids = self._build_item_id_set(validation_dataset) if validation_dataset else set()
```

### 关键方法与算法流程

#### a) 优化主流程

```python
def optimize_prompt(self, prompt, dataset, metric, max_trials=10, **kwargs):
    """
    使用 GEPA 算法优化提示词

    核心流程：
    1. 输入验证和准备
    2. 数据集构建
    3. 基线评估
    4. GEPA 优化执行
    5. 结果重评分
    6. 最优解选择
    """

    # 1. 输入验证
    self._validate_optimization_inputs(prompt, dataset, metric)

    # 2. 构建数据集实例
    train_insts = self._build_data_insts(train_items, input_key, output_key)
    val_insts = self._build_data_insts(val_items, input_key, output_key)

    # 3. 基线评估
    with baseline_evaluation(verbose=self.verbose) as baseline:
        initial_score, baseline_eval_result = self._evaluate_prompt_logged(...)
        baseline.set_score(initial_score)

    # 4. 创建适配器
    adapter = OpikGEPAAdapter(...)

    # 5. 执行 GEPA 优化
    with start_gepa_optimization(...) as reporter:
        logger_instance = RichGEPAOptimizerLogger(...)

        gepa_result = gepa.optimize(
            seed_candidate={"system_prompt": seed_prompt_text},
            trainset=train_insts,
            valset=val_insts,
            adapter=adapter,
            logger=logger_instance,
            **kwargs_gepa
        )

    # 6. 重评分与结果选择
    candidates = getattr(gepa_result, "candidates", [])
    val_scores = getattr(gepa_result, "val_aggregate_scores", [])

    # 选择最佳候选
    best_idx = self._select_best_candidate(rescored, filtered_val_scores)

    return OptimizationResult(...)
```

#### b) 多目标评估完整流程

```python
# 多目标评估完整流程
def evaluate_batch(self, batch, candidate):
    system_text = _extract_system_text(candidate, self._system_fallback)
    prompt_variant = _apply_system_text(self._base_prompt, system_text)

    # 创建智能体
    agent = self._optimizer._instantiate_agent(prompt_variant, agent_class=agent_class)

    # 批量评估
    outputs = []
    scores = []
    trajectories = []

    for inst in batch:
        # 执行推理
        messages = prompt_variant.get_messages(inst.opik_item)
        raw_output = agent.invoke(messages).strip()

        # 评估指标
        metric_result = self._metric(inst.opik_item, raw_output)
        score = float(metric_result.value)

        # 记录结果
        outputs.append({"output": raw_output})
        scores.append(score)
        trajectories.append({
            "input": inst.opik_item,
            "output": raw_output,
            "score": score,
        })

    return EvaluationBatch(outputs=outputs, scores=scores, trajectories=trajectories)
```

### 候选选择策略

#### a) Pareto 选择

```python
def pareto_selection(population, objectives):
    """
    基于 Pareto 支配关系选择
    """
    fronts = non_dominated_sort(population, objectives)

    # 选择所有前沿的解
    selected = []
    for front in fronts:
        if len(selected) + len(front) <= population_size:
            selected.extend(front)
        else:
            # 最后一层使用拥挤距离选择
            remaining_slots = population_size - len(selected)
            last_front_sorted = sort_by_crowding_distance(front, objectives)
            selected.extend(last_front_sorted[:remaining_slots])

    return selected
```

#### b) 最佳候选选择

```python
def _select_best_candidate(self, rescored_scores, gepa_scores):
    """
    选择最佳候选方案
    """
    def _tie_break(idx):
        opik_score = rescored_scores[idx]
        gepa_score = gepa_scores[idx]
        gepa_numeric = float(gepa_score) if isinstance(gepa_score, (int, float)) else float("-inf")
        return opik_score, gepa_numeric, idx

    best_idx = max(range(len(rescored_scores)), key=_tie_break)
    return best_idx
```

---

## 工作流程

### 种群初始化

```mermaid
sequenceDiagram
    participant U as 用户
    participant O as 优化器
    participant G as GEPA引擎
    participant A as 适配器

    U->>O: 提交优化请求
    O->>O: 构建数据集实例
    O->>O: 建立基线性能
    O->>A: 创建GEPA适配器
    A-->>O: 适配器就绪
    O->>G: 调用GEPA优化
    G->>G: 初始化种群
    G-->>O: 返回优化结果
```

**详细流程**：

```python
# GEPA 种群初始化流程
def initialize_population():
    # 1. 保留原始种子提示词
    seed_candidate = {"system_prompt": seed_prompt_text}

    # 2. 构建训练和验证数据集
    train_insts = build_data_insts(train_items, input_key, output_key)
    val_insts = build_data_insts(val_items, input_key, output_key)

    # 3. 创建适配器
    adapter = OpikGEPAAdapter(...)

    # 4. 准备优化参数
    kwargs_gepa = {
        "seed_candidate": seed_candidate,
        "trainset": train_insts,
        "valset": val_insts,
        "adapter": adapter,
        "max_trials": max_trials,
        # ... 其他参数
    }

    return kwargs_gepa
```

### 多目标评估

```mermaid
graph TD
    A[候选方案] --> B[提取系统提示]
    B --> C[构建提示变体]
    C --> D[创建智能体]
    D --> E[批量推理]
    E --> F[多维度评估]
    F --> G[计算适应度]
    G --> H[返回评估结果]
```

**关键步骤**：

1. **提示提取**：从候选方案中提取系统提示文本
2. **变体构建**：将系统提示应用到基础提示
3. **批量推理**：使用 LLM 生成输出
4. **多维评估**：对每个输出计算多个指标
5. **适应度计算**：综合多维指标得到适应度

### Pareto前沿更新

```mermaid
graph LR
    A[新候选] --> B{是否被支配?}
    B -->|是| C[丢弃]
    B -->|否| D[检查是否支配现有解]
    D -->|是| E[移除被支配解]
    E --> F[添加新候选]
    D -->|否| F
    F --> G[更新前沿]
```

**更新算法**：

```python
# Pareto 前沿更新机制
def update_pareto_front(candidates, new_candidate, scores):
    """
    更新 Pareto 前沿
    """
    pareto_front = []

    # 检查新候选是否被支配
    for candidate in candidates:
        if dominates(new_candidate, candidate):
            # 新候选支配现有候选，移除被支配的
            candidates.remove(candidate)
        elif dominates(candidate, new_candidate):
            # 新候选被支配，不添加到前沿
            return candidates

    # 添加新候选到前沿
    candidates.append(new_candidate)
    return candidates
```

### 遗传操作

#### a) 选择操作

```mermaid
graph TD
    A[种群] --> B[锦标赛选择]
    B --> C[选择最佳个体]
    C --> D[进入下一代]
```

**锦标赛选择**：

```python
def tournament_selection(population, fitness_scores, tournament_size=4):
    """
    锦标赛选择
    """
    # 随机选择参赛者
    tournament_indices = random.sample(range(len(population)), tournament_size)

    # 选择最佳者
    best_index = max(tournament_indices, key=lambda i: fitness_scores[i])

    return population[best_index], best_index
```

#### b) 交叉操作

```mermaid
graph TD
    A[父代1] --> C[LLM驱动交叉]
    B[父代2] --> C
    C --> D[混合策略]
    D --> E[生成子代]
```

**LLM驱动的智能交叉**：

```python
def llm_driven_crossover(parent1, parent2, model):
    """
    LLM 驱动的智能交叉
    """
    crossover_prompt = f"""
    请将以下两个提示词智能混合，创建一个新的提示词：

    父代 1：{parent1}
    父代 2：{parent2}

    要求：
    1. 结合两个父代的优点
    2. 保持逻辑连贯
    3. 避免冗余和矛盾

    返回混合后的提示词：
    """

    response = call_llm(model=model, prompt=crossover_prompt)
    return parse_response(response)
```

#### c) 变异操作

```mermaid
graph TD
    A[个体] --> B[选择变异策略]
    B --> C[LLM语义变异]
    C --> D[生成变异体]
```

**语义变异**：

```python
def semantic_mutation(prompt, model, mutation_rate=0.2):
    """
    语义变异
    """
    strategies = ["rephrase", "simplify", "elaborate", "restructure"]
    strategy = random.choice(strategies)

    mutation_prompt = f"""
    请将以下提示词进行 "{strategy}" 变异：

    {prompt}

    返回变异后的提示词：
    """

    response = call_llm(model=model, prompt=mutation_prompt)
    return parse_response(response)
```

---

## 配置参数

### 核心参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `model` | str | "gpt-4o" | 推理模型名称 |
| `n_threads` | int | 6 | 并行评估线程数 |
| `verbose` | int | 1 | 详细程度 |
| `seed` | int | 42 | 随机种子 |
| `name` | str | None | 优化器名称 |

**示例配置**：
```python
optimizer = GepaOptimizer(
    model="gpt-4o",
    n_threads=8,
    verbose=2,
    seed=123,
    name="my-gepa-optimizer",
)
```

### 高级配置

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `max_trials` | int | 10 | 最大试验次数 |
| `reflection_minibatch_size` | int | 3 | 反射批次大小 |
| `candidate_selection_strategy` | str | "pareto" | 候选选择策略 |
| `skip_perfect_score` | bool | True | 跳过完美分数 |
| `perfect_score` | float | 1.0 | 完美分数阈值 |
| `use_merge` | bool | False | 是否使用合并 |
| `max_merge_invocations` | int | 5 | 最大合并调用次数 |
| `track_best_outputs` | bool | False | 是否跟踪最佳输出 |
| `display_progress_bar` | bool | False | 显示进度条 |
| `raise_on_exception` | bool | True | 异常时是否抛出 |

**详细配置**：

```python
# 高级配置示例
result = optimizer.optimize_prompt(
    prompt=prompt,
    dataset=dataset,
    metric=metric,
    max_trials=20,
    n_samples=100,
    reflection_minibatch_size=5,
    candidate_selection_strategy="pareto",
    skip_perfect_score=True,
    perfect_score=1.0,
    use_merge=True,
    max_merge_invocations=10,
    track_best_outputs=True,
    display_progress_bar=True,
    raise_on_exception=True,
    validation_dataset=validation_dataset
)
```

### 基准配置

```python
# 在 benchmark_config.py 中的 GEPA 配置
"gepa": BenchmarkOptimizerConfig(
    class_name="GepaOptimizer",
    params={
        "n_threads": 4,
        "verbose": 1,
        "seed": 42,
    },
    optimizer_prompt_params={
        "max_trials": 30,
        "n_samples": 3,
        "reflection_minibatch_size": 3,
        "candidate_selection_strategy": "pareto",
        "skip_perfect_score": True,
    },
),
```

**不同场景的配置建议**：

| 场景 | max_trials | reflection_minibatch_size | candidate_selection_strategy |
|------|------------|----------------------------|------------------------------|
| **快速原型** | 10 | 3 | "best" |
| **标准优化** | 20 | 5 | "pareto" |
| **深度探索** | 50 | 8 | "diversity" |

---

## 使用示例

### 基本用法

```python
from opik_optimizer import GepaOptimizer, ChatPrompt

# 初始化优化器
optimizer = GepaOptimizer(
    model="gpt-4o",
    n_threads=6,
    verbose=1,
    seed=42
)

# 执行优化
result = optimizer.optimize_prompt(
    prompt=ChatPrompt(
        messages=[
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Question: {input}"}
        ],
        placeholder_inputs=["input"]
    ),
    dataset=dataset,
    metric=my_metric,
    max_trials=10,
    candidate_selection_strategy="pareto"
)

print(f"最佳分数: {result.score:.4f}")
print(f"改进幅度: {result.score - result.initial_score:.4f}")
```

### 多指标优化

```python
# 定义多个指标
metrics = [
    ("accuracy", accuracy_metric),
    ("brevity", brevity_metric),
    ("consistency", consistency_metric)
]

# 多目标优化
result = optimizer.optimize_prompt(
    prompt=initial_prompt,
    dataset=dataset,
    metric=metrics,  # 多个指标
    candidate_selection_strategy="pareto",
    reflection_minibatch_size=5
)

# 分析 Pareto 前沿
for i, candidate in enumerate(result.pareto_front):
    print(f"解 {i+1}:")
    print(f"  准确性: {candidate.accuracy:.3f}")
    print(f"  简洁性: {candidate.brevity:.3f}")
    print(f"  一致性: {candidate.consistency:.3f}")
    print(f"  提示词: {candidate.prompt[:100]}...")
```

### 高级配置

```python
# 高级配置示例
result = optimizer.optimize_prompt(
    prompt=prompt,
    dataset=dataset,
    metric=metric,
    max_trials=20,
    n_samples=100,
    reflection_minibatch_size=5,
    candidate_selection_strategy="pareto",
    skip_perfect_score=True,
    perfect_score=1.0,
    use_merge=True,
    max_merge_invocations=10,
    track_best_outputs=True,
    display_progress_bar=True,
    validation_dataset=validation_dataset
)
```

---

## 与其他优化器对比

### 多目标vs单目标优化

#### a) 单目标优化（传统方法）

```python
# 贝叶斯优化器（单目标）
def optimize(self, prompt, dataset, metric):
    # 单一目标函数
    def objective(params):
        return evaluate_prompt(prompt, dataset, metric)

    # 最大化单一指标
    result = bayesian_optimization(objective, ...)
    return result
```

#### b) 多目标优化（GEPA）

```python
# GEPA 多目标优化
def multi_objective_optimize(prompt, dataset, metrics):
    # 多目标适应度
    def multi_objective(candidate):
        scores = []
        for metric in metrics:
            score = evaluate_prompt(candidate, dataset, metric)
            scores.append(score)
        return scores

    # Pareto 优化
    pareto_front = genetic_algorithm(multi_objective, ...)
    return pareto_front
```

### Pareto最优解的概念

#### a) 单目标最优

在单目标优化中，最优解是明确的：
```
解 A: 分数 = 0.9 → 最优解
解 B: 分数 = 0.8 → 次优
解 C: 分数 = 0.7 → 更差
```

#### b) 多目标 Pareto 最优

在多目标优化中，Pareto 最优解是一组解：
```
解 A: 性能=0.9, 长度=0.5
解 B: 性能=0.8, 长度=0.3
解 C: 性能=0.7, 长度=0.2

三者都是非支配解，构成 Pareto 前沿
```

**对比表格**：

| 维度 | 单目标优化 | 多目标优化（GEPA） |
|------|------------|-------------------|
| **解的数量** | 1个最优解 | 多个非支配解 |
| **权衡处理** | 无法处理 | 自动权衡 |
| **决策支持** | 有限 | 提供多种选择 |
| **复杂度** | 较低 | 较高 |
| **计算成本** | 较低 | 较高 |

### 遗传算法vs其他策略

#### a) 遗传算法优势

```python
# 遗传算法的全局搜索能力
def genetic_algorithm():
    # 1. 多点并行搜索
    population = initialize_population(size=30)

    # 2. 全局信息利用
    for generation in range(generations):
        # 选择、交叉、变异
        population = evolve_population(population)

        # 保持多样性
        maintain_diversity(population)

    return get_best_solutions(population)
```

#### b) 对比其他策略

```python
# 1. 贪心策略 - 局部最优风险
def greedy_optimization():
    current = initial_solution
    while not_optimal(current):
        neighbor = get_best_neighbor(current)
        if neighbor.better_than(current):
            current = neighbor
    return current

# 2. 模拟退火 - 参数敏感
def simulated_annealing():
    current = initial_solution
    for temperature in decreasing_schedule():
        neighbor = random_neighbor(current)
        if acceptance_probability(current, neighbor, temperature):
            current = neighbor
    return current

# 3. 遗传算法 - 全局最优概率高
def genetic_algorithm():
    # 自然的全局优化机制
    return evolve_population()
```

**策略对比**：

| 策略 | 探索能力 | 利用能力 | 参数敏感性 | 全局最优概率 |
|------|----------|----------|------------|--------------|
| **贪心** | 低 | 高 | 低 | 低 |
| **模拟退火** | 中 | 中 | 高 | 中 |
| **遗传算法** | 高 | 中 | 中 | 高 |
| **GEPA** | 极高 | 中 | 中 | 极高 |

---

## 性能优化

### 计算资源优化

#### a) 并行评估

```python
# 多线程并行评估
with ThreadPoolExecutor(max_workers=n_threads) as executor:
    futures = [executor.submit(evaluate_single, candidate) for candidate in candidates]
    results = [future.result() for future in futures]
```

#### b) 缓存优化

```python
# 在适配器中使用数据集项 ID 缓存
self._train_item_ids: set[str] = {
    str(item.get("id")) for item in dataset.get_items() if item.get("id")
}

def _resolve_dataset_for_batch(self, dataset_item_ids: list[str]) -> Dataset:
    """
    基于批次项 ID 的快速数据集解析
    """
    if not dataset_item_ids:
        return self._dataset

    # 检查验证数据集（如果提供）
    if self._validation_dataset is not None and self._val_item_ids:
        if any(id_ in self._val_item_ids for id_ in dataset_item_ids):
            return self._validation_dataset

    return self._dataset
```

### 收敛优化

#### a) 早停机制

```python
# 早停机制
def check_convergence(fitness_history, patience=5, min_delta=0.001):
    if len(fitness_history) < patience + 1:
        return False

    best_fitness = max(fitness_history)
    recent_best = max(fitness_history[-patience:])

    if best_fitness - recent_best < min_delta:
        return True

    return False
```

#### b) 自适应参数调整

```python
def adaptive_parameter_tuning(generation, population, fitness_history):
    """
    根据种群状态动态调整参数
    """
    if generation % 10 == 0:
        # 每10代调整一次
        diversity = calculate_population_diversity(population)

        if diversity < LOW_DIVERSITY_THRESHOLD:
            # 增加变异率
            mutation_rate = min(mutation_rate * 1.2, MAX_MUTATION_RATE)
        elif improvement_rate < LOW_IMPROVEMENT_THRESHOLD:
            # 增加交叉率
            crossover_rate = min(crossover_rate * 1.1, MAX_CROSSOVER_RATE)

    return mutation_rate, crossover_rate
```

### 质量保证

#### a) 多重验证

```python
# 多重验证
def robust_evaluation(candidate, dataset, metric):
    # 1. 训练集评估
    train_score = evaluate_on_subset(candidate, dataset.train, metric)

    # 2. 验证集评估
    val_score = evaluate_on_subset(candidate, dataset.validation, metric)

    # 3. 测试集评估
    test_score = evaluate_on_subset(candidate, dataset.test, metric)

    # 4. 交叉验证
    cv_score = cross_validate(candidate, dataset, metric)

    return {
        "train": train_score,
        "validation": val_score,
        "test": test_score,
        "cross_validation": cv_score
    }
```

#### b) 鲁棒性测试

```python
# 鲁棒性测试
def robustness_test(candidate, dataset, metric, perturbation_types):
    """
    对候选方案进行鲁棒性测试
    """
    robustness_scores = []

    for perturbation in perturbation_types:
        perturbed_dataset = apply_perturbation(dataset, perturbation)
        score = evaluate_prompt(candidate, perturbed_dataset, metric)
        robustness_scores.append(score)

    robustness = {
        "mean": np.mean(robustness_scores),
        "std": np.std(robustness_scores),
        "min": np.min(robustness_scores),
        "max": np.max(robustness_scores),
    }

    return robustness
```

---

## 最佳实践

### 参数调优

#### a) 种群大小调优

```python
def optimize_population_size(dataset_size, complexity):
    """
    根据数据集大小和任务复杂度优化种群大小
    """
    if dataset_size < 100 and complexity == "low":
        return 10  # 小种群快速探索
    elif dataset_size < 1000 and complexity == "medium":
        return 20  # 中等种群平衡探索与开发
    elif dataset_size >= 1000 or complexity == "high":
        return 30  # 大种群深度探索
    else:
        return 15  # 默认种群大小
```

#### b) 变异率调优

```python
# 动态变异率调整
def adaptive_mutation_rate(generation, total_generations, diversity):
    """
    根据代际和多样性调整变异率
    """
    # 初始高变异率促进探索
    initial_rate = 0.3
    # 后期低变异率促进收敛
    final_rate = 0.1

    # 线性插值
    progress = generation / total_generations
    base_rate = initial_rate * (1 - progress) + final_rate * progress

    # 根据多样性调整
    if diversity < LOW_DIVERSITY_THRESHOLD:
        base_rate *= 1.5  # 低多样性时增加变异

    return min(base_rate, MAX_MUTATION_RATE)
```

### 性能优化技巧

#### a) 计算资源分配

```python
# 根据数据集大小调整参数
def optimize_for_dataset_size(dataset_size):
    if dataset_size < 100:
        return {
            "max_trials": 10,
            "reflection_minibatch_size": 3,
            "n_threads": 4
        }
    elif dataset_size < 1000:
        return {
            "max_trials": 20,
            "reflection_minibatch_size": 5,
            "n_threads": 6
        }
    else:
        return {
            "max_trials": 30,
            "reflection_minibatch_size": 8,
            "n_threads": 8
        }
```

#### b) 早停策略

```python
# 智能早停
def smart_early_stopping(fitness_history, patience=5, min_delta=0.001):
    """
    基于 fitness 趋势的智能早停
    """
    if len(fitness_history) < patience * 2:
        return False

    # 计算最近几代的改进率
    recent_fitness = fitness_history[-patience:]
    improvement_trend = np.polyfit(range(len(recent_fitness)), recent_fitness, 1)[0]

    # 如果改进趋势平缓，触发早停
    if improvement_trend < min_delta:
        return True

    return False
```

### 常见问题

#### Q1: Pareto前沿太小？

**可能原因**：
- 种群大小不足
- 目标函数相关性过高
- 变异率过低

**解决方案**：
```python
# 1. 增加种群大小
optimizer = GepaOptimizer(
    population_size=50,  # 增加种群
)

# 2. 调整变异率
optimizer = GepaOptimizer(
    mutation_rate=0.3,  # 增加变异
)

# 3. 增强目标差异
# 确保多个目标相互独立
```

#### Q2: 收敛速度慢？

**解决方案**：
```python
# 1. 使用更高效的候选选择策略
optimizer.optimize_prompt(
    candidate_selection_strategy="best"  # 使用最佳选择加速收敛
)

# 2. 调整参数
optimizer.optimize_prompt(
    max_trials=50,  # 增加试验次数
    reflection_minibatch_size=8  # 增加批次大小
)
```

#### Q3: 计算资源不足？

**解决方案**：
```python
# 1. 减少并行度
optimizer = GepaOptimizer(
    n_threads=2,  # 减少线程数
)

# 2. 使用子集进行优化
subset_dataset = dataset[:500]  # 使用子集

# 3. 启用早停
optimizer.optimize_prompt(
    patience=5,  # 早停耐心值
)
```

#### Q4: 如何选择合适的候选策略？

**策略选择指南**：

```python
# 1. "pareto" - 多目标平衡
if multiple_important_objectives:
    strategy = "pareto"

# 2. "best" - 快速收敛
if limited_computational_budget:
    strategy = "best"

# 3. "diversity" - 探索能力
if need_diverse_solutions:
    strategy = "diversity"

# 4. "random" - 随机探索
if debugging_or_testing:
    strategy = "random"
```

#### Q5: 如何验证结果质量？

```python
# 多重验证策略
def validate_result_quality(candidate, dataset, metric):
    # 1. 交叉验证
    cv_score = cross_validate(candidate, dataset, metric, k=5)

    # 2. 鲁棒性测试
    robust_score = robustness_test(candidate, dataset, metric)

    # 3. 稳定性测试
    stability_score = stability_test(candidate, dataset, metric, runs=10)

    # 综合评估
    quality_score = (cv_score + robust_score + stability_score) / 3

    return {
        "cross_validation": cv_score,
        "robustness": robust_score,
        "stability": stability_score,
        "overall": quality_score
    }
```

---

## 技术优势与局限

### 优势

1. **多目标平衡**
   - 同时优化多个评估指标
   - 寻找权衡点而非单一最优
   - 提供多种解决方案

2. **全局搜索能力强**
   - 遗传算法的自然进化机制
   - 避免局部最优陷阱
   - 保持种群多样性

3. **智能适应**
   - 基于种群状态的动态调整
   - 自适应变异与选择
   - 智能交叉策略

4. **高效并行**
   - 多线程批量评估
   - 并行遗传操作
   - 充分利用计算资源

5. **鲁棒性强**
   - Pareto前沿维护
   - 多样性保护机制
   - 早停与收敛控制

### 局限性

1. **计算复杂度高**
   - 多目标评估成本高
   - Pareto前沿维护复杂
   - 需要更多计算资源

2. **参数调优困难**
   - 多个超参数需要调整
   - 参数间相互影响
   - 缺乏统一的调优指南

3. **结果选择复杂**
   - 多个非支配解需人工选择
   - 权衡决策需要领域知识
   - 可能导致选择困难

4. **收敛速度**
   - 相比单目标优化收敛慢
   - 遗传操作可能低效
   - 需要更多试验次数

### 适用场景

| 场景 | 推荐度 | 说明 |
|------|--------|------|
| **多指标优化** | ⭐⭐⭐⭐⭐ | 最适合的场景 |
| **复杂推理任务** | ⭐⭐⭐⭐ | 遗传算法善于处理复杂性 |
| **大规模搜索** | ⭐⭐⭐⭐ | 全局搜索能力强 |
| **快速原型** | ⭐⭐ | 计算成本较高 |
| **单指标优化** | ⭐⭐ | 可能过度复杂 |

### 未来改进方向

1. **自适应参数调整**
   - 基于种群状态的自动参数优化
   - 减少人工调参需求
   - 提高算法易用性

2. **混合优化策略**
   - 结合局部搜索加速收敛
   - 多阶段优化策略
   - 动态策略切换

3. **并行化优化**
   - 分布式遗传算法
   - GPU加速评估
   - 云计算资源利用

4. **智能解选择**
   - 自动推荐最优解
   - 基于用户偏好的选择
   - 交互式决策支持

---

## 总结

GEPA 优化器代表了**多目标进化优化**在提示词优化领域的成功应用。通过巧妙结合遗传算法与 Pareto 优化，它实现了：

### 核心创新

1. **多目标平衡优化**：在多个评估指标间找到最优权衡点
2. **遗传算法驱动**：全局搜索与自然进化机制
3. **Pareto前沿维护**：动态记录和更新非支配解集合
4. **智能遗传操作**：LLM驱动的语义变异与交叉
5. **自适应优化**：基于种群状态的动态参数调整

### 与其他优化器的对比

| 维度 | GEPA | 进化式 | 贝叶斯 | MetaPrompt |
|------|------|--------|--------|------------|
| **优化目标** | 多目标 | 单目标 | 单目标 | 单目标 |
| **方法论** | 遗传+Pareto | 遗传算法 | TPE采样 | LLM推理 |
| **解的数量** | 多个（非支配） | 单个最优 | 单个最优 | 单个最优 |
| **探索能力** | 极强 | 强 | 中等 | 中等 |
| **计算成本** | 高 | 高 | 中等 | 高 |
| **适用场景** | 多指标权衡 | 大规模搜索 | 高效搜索 | 复杂推理 |

### 最佳实践

1. **合理设置种群大小**：平衡探索与计算成本
2. **优化评估函数**：确保多指标评估的准确性
3. **监控收敛过程**：避免过早收敛或过度优化
4. **验证结果可靠性**：使用独立测试集验证
5. **多重验证策略**：交叉验证、鲁棒性测试等

### 适用场景

- **多指标权衡任务**：需要平衡多个评估指标的场景
- **复杂提示词优化**：大规模搜索空间的全局优化
- **多解方案需求**：需要提供多个可选解的场景
- **探索与利用平衡**：需要在探索新方案和利用已知优解间平衡

GEPA 优化器为复杂的多目标优化问题提供了强有力的解决方案，是 Opik Optimizer 中的高级优化算法，特别适合需要在多个目标间寻找平衡的复杂任务。

---

**文档版本**：v1.0
**最后更新**：2026-01-06
**相关文档**：
- [01-概览](01-概览.md)
- [02-MetaPrompt优化器](02-MetaPrompt优化器.md)
- [03-进化优化器](03-进化优化器.md)
- [04-贝叶斯优化器](04-贝叶斯优化器.md)
- [05-层次反射优化器](05-层次反射优化器.md)
- [07-参数优化器](07-参数优化器.md)
