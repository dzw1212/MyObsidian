# 五个子系统

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222204902.png)

- 指令 子系统：创建 `AGENTS.md` （或 `CLAUDE.md` ），内容包括项⽬概览和目的、技术栈和版本、⾸次运行命令、不可违反的硬约束、指向更详细⽂档的链接。

- ⼯具 子系统：确保 `agent` 有⾜够的工具访问权限。不要因为"安全考虑"把 `shell` 给禁了，`agent` 连 `pip install` 都跑不了，还怎么⼲活？但也别什么都开放，按最小权限原则来。

- 环境 子系统：让环境状态自描述。用 `pyproject.toml` 或 `package.json` 锁定依赖，用 `.nvmrc`用 `.python-version` 指定运行时版本，用 `Docker` 或 `devcontainer` 让环境可重现。

- 状态 子系统：长任务必须有进度跟踪。用⼀个简单的 `PROGRESS.md` ⽂件记录：哪些做完了，哪些在做，哪些被阻塞。每个会话结束前更新，下一个会话开始时读取。

- 反馈 子系统：这是投⼊产出比最⾼的子系统。在 `AGENTS.md` 里显式列出验证命令：
	```text
	验证命令：
	- 测试：pytest tests/ -x
	- 类型检查：mypy src/ --strict
	- Lint：ruff check src/
	- 完整验证：make check（包含以上全部）
	```

# 仓库即世界

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210856.png)


*仓库⾥不存在的信息，对 agent 来说等于不存在。* 他们把这称为"**仓库即规范**"原则，即仓库本身就是最高权威的规范文档；

*关键信息应该放在 agent 最先看到的位置，而不是藏在目录深处。*
*文档和代码脱节是最大的敌⼈，比没有文档更危险的是过时的文档。*


所有 `agent` 需要知道的东西，都需要显式地写下来，放在仓库中可以访问的地方；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210110.png)

如何检验仓库内的内容是否详细？——问 `agent` 五个问题：

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222210244.png)

# 精简指令文件

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222212000.png)

过长的`AGENTS.md`会挤占上下文、混淆优先级、积累过时规则；
一个推荐的`AGENTS.md`的结构：

```markdown
# AGENTS.md
## 项⽬概览
Python 3.11 FastAPI 后端，PostgreSQL 15 数据库。

## 快速开始
- 安装：`make setup`
- 测试：`make test`
- 完整验证：`make check`
  
## 硬约束
- 所有 API 必须⾛ OAuth 2.0 认证
- 所有数据库查询必须⽤ SQLAlchemy 2.0 语法
- 所有 PR 必须通过 pytest + mypy --strict + ruff check
  
## 专题⽂档
- API 设计规范 (`docs/api-patterns.md`)——添加新端点时必读
- 数据库操作约束 (`docs/database-rules.md`)——涉及数据库修改时必读
- 测试标准 (`docs/testing-standards.md`)——编写测试时参考
```


# 跨会话任务保持上下文连续

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261222212810.png)

*每次操作的结果都应该在仓库⾥留下可追溯的痕迹。*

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