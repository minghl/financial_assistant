# 个人理财助手 — 项目说明

TS/Node 背景的速查入口：怎么启动、每个文档/目录是干嘛的。

## 一、启动步骤（对照 npm i / npm run）

| 你熟悉的 npm 流程 | 这个项目对应的命令 |
|---|---|
| `npm install` | 依赖已经装好在 `.venv/` 里了，不用重装。如果换了台机器要重装：`uv venv && uv pip install -e ".[dev]"`（或 `pip install -e ".[dev]"`） |
| 配置 `.env` | `cp .env.example .env`，然后编辑 `.env` 填 `ANTHROPIC_API_KEY` 和/或 `DEEPSEEK_API_KEY`（至少填一个，看 `.env` 里 `AGENT_LLM_*` 配置的是哪个 provider） |
| `npm run start` / `npm run dev` | `.venv/bin/python -m financial_assistant.cli.repl`（或先 `source .venv/bin/activate` 再 `python -m financial_assistant.cli.repl`） |
| `npm test` | `.venv/bin/python -m pytest` |
| 灌一些种子数据方便调试 | `.venv/bin/python scripts/seed_demo_data.py` |

**最小启动路径**（第一次跑）：

```bash
cp .env.example .env        # 1. 建 .env，填 API key
.venv/bin/python scripts/seed_demo_data.py     # 2.（可选）灌点演示数据
.venv/bin/python -m financial_assistant.cli.repl   # 3. 启动交互式 REPL
```

启动后会看到 `个人理财助手（输入 /exit 退出）`，直接输入中文问题（比如"今天午饭花了35块"），`/exit` 退出。

## 二、根目录文档

| 文件 | 是什么 |
|---|---|
| [chat-supervisor-plan-wise-wigderson.md](chat-supervisor-plan-wise-wigderson.md) | **原始实施计划**。项目立项时和 AI 讨论出的完整设计文档：为什么选 Supervisor 而不是 Router、Agent 划分、项目结构、数据模型、LangGraph 节点设计。看这个文档能理解"为什么代码长这样"，是设计意图的唯一来源。 |
| [CHEATSHEET_TS_TO_PYTHON.md](CHEATSHEET_TS_TO_PYTHON.md) | **TS→Python 概念对照表**，按开发的 milestone（M0~M6）组织，每遇到一个新 Python/生态概念就在这里对应到 TS 里的等价物（比如 `.venv` ≈ `node_modules`，`pydantic` ≈ `zod`）。学 Python 语法遇到"这在 TS 里是什么"就查这个文件。 |
| `.env.example` | 环境变量模板，说明需要哪些 key、每个 Agent 默认用哪个 LLM provider。真正生效的 `.env` 不进 git（见 `.gitignore`）。 |
| `pyproject.toml` | ≈ `package.json`。声明依赖、Python 版本要求、pytest 配置、打包配置，三合一。 |
| `.gitignore` | 排除 `.venv/`、`__pycache__/`、`data/*.db`、`.env` 等本地/生成文件。 |

## 三、源码目录 `src/financial_assistant/`

| 目录/文件 | 职责 |
|---|---|
| `config.py` | 全局配置：读 `.env`，声明每个 Agent 用哪个 LLM provider（≈ 用 zod 校验 `process.env`）。 |
| `cli/repl.py` | 交互式命令行入口：`while True: input() → graph.invoke() → print()`。 |
| `llm/` | LLM provider 抽象层：`base.py`（接口）、`anthropic_provider.py`、`deepseek_provider.py`（两个实现）、`factory.py`（`get_llm(agent_name)` 按配置返回对应 provider）。 |
| `schemas/` | Pydantic 数据模型（≈ Zod DTO），故意和数据库模型分开：`common.py`（`AgentResult` 统一返回信封）、`transactions.py`、`budget.py`、`router.py`（意图分类结构）、`state.py`（`AppState`，LangGraph 的共享状态）。 |
| `storage/` | 数据层：`database.py`（SQLAlchemy engine/session，≈ Prisma client）、`models.py`（表结构：`Transaction`/`Category`/`Budget`）、`repository.py`（CRUD）。 |
| `agents/supervisor/` | 核心编排：`graph.py`（LangGraph 状态机搭建）、`nodes.py`（每个节点的逻辑：分类意图→分发→校验结果→决定是否再分发）、`prompts.py`。 |
| `agents/bookkeeping/` | 记账 Agent：`agent.py`（对话循环）、`tools.py`（记账/查询的具体工具函数）、`prompts.py`。 |
| `agents/budget/` | 预算/现金流 Agent：`agent.py`、`calculations.py`（**纯函数**，预算计算/现金流预测，不碰 LLM，保证金融计算是确定性代码而不是 LLM 算术）、`prompts.py`。 |
| `agents/subscription/`、`agents/investment/`、`agents/annual_planning/` | 未来 Agent 的占位目录（目前只有空的 `__init__.py`），架构上预留但 MVP 不实现。 |
| `agents/tool_loop.py` | 记账/预算 Agent 共用的"LLM 调工具→执行→喂回结果"循环逻辑，抽出来避免重复。 |
| `market_data/` | 未来接入 akshare（A股）/yfinance（境外）行情数据的占位目录。 |

## 四、`scripts/` — 手动验证用的独立脚本

| 脚本 | 用途 | 用法 |
|---|---|---|
| `seed_demo_data.py` | 往 SQLite 灌一批演示交易/预算数据，方便跑 CLI 时数据库里有内容可查 | `python scripts/seed_demo_data.py` |
| `verify_llm_providers.py` | 给 Anthropic 和 DeepSeek 各发一个简单问题，验证 API key 和网络配置是否跑通 | `python scripts/verify_llm_providers.py` |
| `manual_test_bookkeeping.py` | 跑一句记账指令，检查 SQLite 是否真的生成了记录 | `python scripts/manual_test_bookkeeping.py "今天午饭花了35块"` |

## 五、`tests/` — 测试

| 目录 | 内容 |
|---|---|
| `tests/unit/` | 纯单元测试：预算计算、交易仓储、LLM 工厂、记账/预算工具函数。不依赖真实 LLM/网络。 |
| `tests/integration/` | `test_supervisor_graph.py`：验证 LangGraph 图的编排逻辑（单分发/并行分发/再分发循环），LLM 调用全部用 `monkeypatch` 换成假实现。 |
| `tests/eval/` | `trap_questions.yaml` + `test_trap_questions.py`：用真实/半真实对话测试 Agent 的"陷阱问题"表现，没配 API key 时自动 `SKIPPED`。 |
| `tests/conftest.py` | 全局共享的 pytest fixture（数据库 session 等）。 |

跑测试：`.venv/bin/python -m pytest`（跑单个文件：`pytest tests/unit/test_budget_calculations.py`）。

## 六、数据

`data/financial_assistant.db` — SQLite 数据库文件，`.gitignore` 已排除，删掉重新跑 `seed_demo_data.py` 即可重建。
# financial_assistant
