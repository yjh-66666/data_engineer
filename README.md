# DataEngineer — AI 驱动的数据工程 SQL Agent

基于多节点工作流编排的智能数据工程助手：将自然语言问题自动转换为可执行的 SQL，并通过语义检索、生成验证与反思修复，保证输出 SQL 的准确性与跨数据库方言兼容性。

## 核心特性

- **自然语言生成 SQL**：完整链路「意图理解 → Schema 链接 → 上下文检索 → SQL 生成 → 执行验证 → 结果输出」
- **多数据库方言支持**：MySQL / PostgreSQL / DuckDB / SQLite / Snowflake / StarRocks 等，跨方言语法差异由 `sqlglot` 统一处理
- **向量语义检索**：基于 LanceDB，对 Schema 元数据、平台文档、参考 SQL 做语义搜索；索引按数据规模自动切换 `IVF_FLAT` / `IVF_PQ`
- **混合检索**：BM25 关键词匹配（tantivy）+ 向量相似度（LanceDB）结合，多字段加权提升召回与覆盖度
- **生成反思闭环**：语法 / 列名 / 逻辑错误分类处理，`ReflectNode` + `FixNode` 实现「验证 → 分析 → 修复」自动迭代
- **工作流 DAG 编排**：节点工厂模式管理生命周期，支持条件分支与并行执行
- **多入口形态**：CLI、交互式 TUI、FastAPI 服务、MCP Server、飞书 / Slack 网关

## 架构概览

```mermaid
flowchart LR
    A[BeginNode] --> B[SelectionNode]
    B --> C[SchemaLinkingNode]
    C --> D[DocSearchNode<br/>文档检索]
    D --> E[GenerateSQLNode]
    E --> F[ExecuteSQLNode]
    F --> G{验证通过?}
    G -- 否 --> H[ReflectNode]
    H --> I[FixNode]
    I --> E
    G -- 是 --> J[OutputNode]
```

- 每个阶段由独立 `Node` 处理，通过 `Node.new_instance()` 工厂方法按 `node_type` 动态创建，新增节点只需扩展一个分支。
- 工作流状态由 `Workflow` 统一承载，`Context` / `SQLContext` 记录 Schema、参考 SQL 与反思历史。

## 快速开始

### 环境要求

- Python >= 3.12

### 安装

```bash
pip install -e .
# 或使用安装脚本
./install.sh
```

### 配置

复制配置模板并填入 LLM API Key：

```bash
cp conf/agent.yml.example conf/agent.yml
```

编辑 `conf/agent.yml`，在 `providers` 下填入所用模型的 `api_key`（支持 openai / deepseek / anthropic / gemini 等）。

### 运行

```bash
# 交互式 TUI / CLI
dataengineer-cli

# 直接生成 SQL
dataengineer-agent --query "查询每个部门平均薪资最高的前 3 名员工"

# 启动 API 服务
dataengineer-api

# 启动 MCP Server
dataengineer-mcp
```

## 支持的数据库

| 类别 | 数据库 |
|------|--------|
| 关系型 | MySQL、PostgreSQL、SQL Server (MSSQL)、SQLite |
| 分析型 | DuckDB、Snowflake、StarRocks、Spark、Hive、ClickHouse |
| 其他 | 可通过 SQLAlchemy 扩展任意方言 |

## 目录结构

```
data_engineer/
├── dataengineer/          # 核心包
│   ├── agent/             # 工作流编排与节点实现（Node / Reflect / Fix 等）
│   ├── storage/           # 向量检索（LanceDB）、文档与参考 SQL 存储
│   ├── configuration/     # 配置加载与节点类型定义
│   ├── cli/               # CLI / TUI 交互入口
│   ├── api/               # FastAPI 服务
│   ├── gateway/           # 飞书 / Slack 等渠道网关
│   └── schemas/           # 数据模型（SqlTask / SQLContext / Context 等）
├── conf/                  # 配置模板（*.example）
├── benchmark/             # BIRD / Spider2 等评测脚本
├── quickstart/            # Superset / Airflow 快速启动编排
├── tests/                 # 单元 / 集成测试
└── scripts/               # 辅助与检索优化脚本
```

## License

Apache-2.0
