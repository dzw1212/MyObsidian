# 五个子系统

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222204902.png)

- 指令 子系统：创建 `AGENTS.md` （或 `CLAUDE.md` ），内容包括项目概览和目的、技术栈和版本、首次运行命令、不可违反的硬约束、指向更详细文档的链接。

- 工具 子系统：确保 `agent` 有足够的工具访问权限。不要因为“安全考虑”把 `shell` 给禁了，`agent` 连 `pip install` 都跑不了，还怎么干活?但也别什么都开放，按最小权限原则来。

- 环境 子系统：让环境状态自描述。用 `pyproject.toml` 或 `package.json` 锁定依赖，用 `.nvmrc`用 `.python-version` 指定运行时版本，用 `Docker` 或 `devcontainer` 让环境可重现。

- 状态 子系统：长任务必须有进度跟踪。用一个简单的 `PROGRESS.md` 文件记录：哪些做完了，哪些在做，哪些被阻塞。每个会话结束前更新，下一个会话开始时读取。

- 反馈 子系统：这是投入产出比最高的子系统。在 `AGENTS.md` 里显式列出验证命令：
	```text
	验证命令:
	- 测试:pytest tests/ -x
	- 类型检查:mypy src/ --strict
	- Lint:ruff check src/
	- 完整验证:make check(包含以上全部)
	```

# 仓库即世界

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210856.png)


*仓库里不存在的信息，对 agent 来说等于不存在。* 他们把这称为“**仓库即规范**”原则，即仓库本身就是最高权威的规范文档；

*关键信息应该放在 agent 最先看到的位置，而不是藏在目录深处。*
*文档和代码脱节是最大的敌人，比没有文档更危险的是过时的文档。*


所有 `agent` 需要知道的东西，都需要显式地写下来，放在仓库中可以访问的地方；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210110.png)

如何检验仓库内的内容是否详细?——问 `agent` 五个问题：

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210244.png)

# 精简指令文件

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222212000.png)

过长的`AGENTS.md`会挤占上下文、混淆优先级、积累过时规则；
一个推荐的`AGENTS.md`的结构：

```markdown
# AGENTS.md
## 项目概览
Python 3.11 FastAPI 后端,PostgreSQL 15 数据库。

## 快速开始
- 安装:`make setup`
- 测试:`make test`
- 完整验证:`make check`
  
## 硬约束
- 所有 API 必须走 OAuth 2.0 认证
- 所有数据库查询必须用 SQLAlchemy 2.0 语法
- 所有 PR 必须通过 pytest + mypy --strict + ruff check
  
## 专题文档
- API 设计规范 (`docs/api-patterns.md`)——添加新端点时必读
- 数据库操作约束 (`docs/database-rules.md`)——涉及数据库修改时必读
- 测试标准 (`docs/testing-standards.md`)——编写测试时参考
```


# 跨会话任务保持上下文连续

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222212810.png)

*每次操作的结果都应该在仓库里留下可追溯的痕迹。*

1. 进度文件 `PROGRESS.md`：
	- 当前状态
	- 已完成的项目
	- 进行中的项目
	- 已知问题
	- 下一步的规划
2. 决策文件 `DECISIONS.md`：
	- 日期时间，使用该决策的原因、否决方案
3. `git commit`时的`message`写明做了什么工作
4. 会话初始化流程 `init.sh`：
	- 每次会话开始时做什么
		读`xxx.md`获取信息，从`xxx.md`的下一步继续开始工作
	- 每次会话结束时做什么
		更新`xxx.md`，提交并写明工作内容

# 划清任务的边界

*注意力是有限的资源。*
*少做但做完 永远优于 多做但做半。*

最好每个任务只做一个功能，宽泛的提示词会让 `agent` 同时开几条线，每条线都在争抢同一份上下文。

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261223001058.png)

- 过度延伸（`Overreach`）：`agent` 在一次会话中激活的任务数量超过最优值。这是可以量化的——同时做 5 个功能但 0 个跑通，就是 `overreach`。

- 不足完成（`Under-finish`）：已启动的任务中，通过端到端验证的比例低于阈值。写了代码没跑通测试，就是 `under-finish`。

- `WIP` 限制（`Work-in-Progress Limit`）：来自 `Kanban` 方法论，核心思想是限制同时在进行的任务数量。对于 `agent`，`WIP=1` 是最安全的默认值，做完一个再做下一个。

- 完成证据（`Completion Evidence`）：一个任务从“进行中”变成“已完成”必须满足的可验证条件。没有这个，`agent` 会用“代码看起来没问题”代替“行为通过测试”。

- 范围表面（`Scope Surface`）：一个 `DAG` 结构，每个节点是一个工作单元，边是依赖关系。状态只有四种：未开始、进行中、阻塞、已通过。

- 完成压力（`Completion Pressure`）：`harness` 通过 `WIP` 限制和完成证据要求共同产生的约束力，迫使 `agent` 先完成当前任务再开始新任务。

---

解决方法：
1. 强制`WIP=1`
	`AGENTS.md`中添加：
	
```Markdown
## ⼯作规则
  -  每次只做⼀个功能点
  -  当前功能点端到端验证通过后，才能开始下⼀个
  - 不要在实现功能 A 时"顺便"重构功能 B
```

2. 详细定义每个任务，怎样通过验证才算完成，持续监控`VCR`（`Verified Completion Rate`）= 已通过验证的任务数 / 已启动的任务数。`VCR` < 1.0 时，阻⽌新任务启动；

# 添加功能清单

没有功能清单（`feature list`），用户和 `agent` 对“任务已完成”的理解是不一致的；

*功能清单是所有 harness 组件依赖的基础数据结构，不是给⼈看的备忘录，调度器、验证器、交接器都要读取它才能⼯作。*

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261223005853.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261223005824.png)

每个功能的三个要素：
1. **行为描述**：做什么；
2. **验证命令**：怎么算做完；
3. **当前状态**：由`harness`而非`agent`管理；
	- `not_started`
	- `active`
	- `blocked`：如果需要其他前置功能先完成，则阻塞；
	- `passing`：从`active`到该状态的唯一方式就是验证命令通过；

在`AGENTS.md`中写明规则：
```Markdown
# 功能清单规则
- 功能清单⽂件: /docs/features.md
- 每次只激活⼀个功能项
- 功能项验证命令必须通过才能标为 passing
- 不要修改功能清单的状态，由验证脚本⾃动更新
```

# 使运行过程可观测

*没有可观测性，agent 在不确定状态中做决策，评估变成主观判断，重试变成盲目摸索。*

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261223013838.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261223015123.png)

## 方案一：一个模型，一个会话

这是最简单的实现方式，这种方案能够实现基本的评估流程；
缺点是它仍然记得自己之前的设计思路，容易为自己的作品找理由，产生自我评价偏差。

在 `AGENTS.md` 中规定：
```markdown
## 工作流程

### 第一阶段：规划
分析用户需求，制定验收标准。

### 第二阶段：生成
按照验收标准完成建模任务。

### 第三阶段：评估
切换至评估者角色，检查生成结果。
逐条对照验收标准，输出评审报告。

### 第四阶段：修正
根据评审结果修改模型，重新验证。
```

整个过程只有一个 Codex 会话。

```mermaid
flowchart LR
    A[同一个 Agent] --> B[扮演生成者]
    B --> C[扮演评估者]
    C --> D{通过?}
    D -->|否| B
    D -->|是| E[交付]
```


## 方案二：一个模型，两个独立会话

这种方式的优势在于上下文隔离，评估者不知道生成者之前经历了多少次失败、为什么做出某项妥协，它可以直接根据成品判断质量；

打开两个 Codex 会话，使用完全相同的模型：
- 会话 A：生成者
	你负责根据参考图完成建模，遵循项目中的验收标准，完成后保存模型及渲染结果。
- 会话 B：评估者
	你负责独立评审模型。阅读验收标准，观察参考图与渲染结果，找出不符合要求的地方。不要修改模型，只输出评审报告。
两个会话通过项目文件交换信息；

```mermaid
flowchart TD
    A[验收标准] --> B[Codex 会话 A]
    A --> C[Codex 会话 B]
    B --> D[模型及渲染结果]
    D --> C
    C --> E[评审报告]
    E --> B
```

## 方案三：一个主 Agent，多个子 Agent

只需要面对一个主 Agent，由主 Agent 负责组织工作；
```text
你是本项目的主 Agent，负责整体任务管理与调度。

请创建两个子 Agent：

Generator
- 负责 Blender 建模。
- 负责根据评审意见修改模型。
Evaluator
- 负责独立评价建模结果。
- 对照参考图和验收标准检查模型。
- 禁止修改模型本身。
执行流程：
1. 让 Generator 拟定任务合同。
2. 让 Evaluator 审核任务合同。
3. 合同确认后开始建模。
4. Generator 完成后，交给 Evaluator 独立评审。
5. 未通过则返回 Generator 修改。
6. 最多进行三轮修正，仍未通过则向我报告。
7. 保存每一轮的模型及评审记录
```

这些 Agent 可以全部使用相同的 GPT 模型，但分别拥有自己的：
- 系统指令
- 上下文
- 工具权限
- 专业知识
- 工作目标
只需要下达一次任务，具体的分工和评审可以由支持子 Agent 的执行框架负责调度；

```mermaid
flowchart TD
    U[你] --> M[主 Agent]
    M --> P[规划 Agent]
    P --> S[任务合同]
    S --> G[生成 Agent]
    S --> E[评估 Agent]
    G --> R[模型与渲染结果]
    R --> E
    E -->|不通过| G
    E -->|通过| M
    M --> F[最终交付]
```


## 方案四：不同模型相互评估

比如：
- GPT 负责生成。
- Claude 负责评估。

这种方案可能利用不同模型的能力差异，减少某些共同的判断偏差，但也增加了成本、集成难度和管理复杂度；

# 自动循环取代手动驱动

![image.png|500](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261224123124.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261224123551.png)

*每个并行 agent 在独⽴的 git worktree 中⼯作，物理上避免文件碰撞。是多 agent 并行运行的基础设施前提。*

