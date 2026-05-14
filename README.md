# 医疗问诊智能体 (Medical ROB)

## 项目概述

基于 Spring AI + Alibaba Agent Framework 的多智能体医疗问诊系统，支持药品查询、症状分析、意图识别、报告生成等功能。

## 一、核心概念：什么是 Harness

**Harness = 驾驭层**，是整个系统的"控制中枢"。

类比马车：Agent 是马，Harness 就是缰绳——它负责连接、控制、调度，把各个 Agent 的能力串联起来形成完整的业务流程。

```
用户在 Controller 说"布洛芬是治什么病的药？"
    ↓
App 层接收请求，调用 Harness
    ↓
Harness 作为"领域核心"：
  1. 理解用户意图（Agent）
  2. 决策下一步做什么（Supervisor）
  3. 调用工具检索知识（RAG）
  4. 监控执行过程（Middleware）
  5. 评估结果质量（Evaluation）
  6. 记住对话上下文（Memory）
    ↓
返回结构化响应给 App 层
```

**Harness 不是框架，是设计思想**：把 AI Agent 的编排逻辑从业务代码中分离出来，形成独立的"智能体控制域"。

---

## 二、DDD 与 Harness 的结合

项目采用标准的 DDD 分层结构，但**业务复杂度在 Harness 这一层**，而非传统的 Service 层。

```
┌─────────────────────────────────────────────────────────────┐
│  app/                    # 应用层（Application）              │
│  ├── controller/        # 接收 HTTP 请求                    │
│  ├── service/           # 应用服务（编排 Harness）          │
│  ├── domain/            # 领域实体（持久化日志）             │
│  └── exception/         # 应用异常                           │
└──────────────────────────────┬────────────────────────────────┘
                               │ 调用 Harness
┌──────────────────────────────▼────────────────────────────────┐
│  harness/               # 核心业务域（Domain Core）           │
│  ├── agent/            # AI Agent 编排逻辑                    │
│  ├── middleware/       # 中间件（日志、限流、监控）           │
│  ├── rag/             # 知识检索                            │
│  ├── state/            # 状态定义                            │
│  ├── memory/           # 对话记忆                            │
│  ├── llm/              # LLM 调用封装                        │
│  ├── checkpoint/       # 状态持久化                          │
│  ├── evaluate/         # 评估                                │
│  ├── compress/        # 对话压缩                            │
│  └── tools/            # 工具（MCP、Skill、Sandbox）          │
└──────────────────────────────┬────────────────────────────────┘
                               │ 使用基础设施
┌──────────────────────────────▼────────────────────────────────┐
│  基础设施层                                                  │
│  MySQL · PostgreSQL · Redis · Neo4j · EasySearch · Qdrant    │
└─────────────────────────────────────────────────────────────┘
```

### 分工原则

| 层级 | 职责 | 你不应该在这里做的事 |
|------|------|---------------------|
| **App 层** | 请求路由、参数校验、返回值适配 | 不要写业务判断逻辑 |
| **Harness 层** | Agent 编排、中间件编排、RAG 调用、状态管理 | 不要直接写 SQL、调用外部 HTTP |
| **基础设施层** | 数据持久化、缓存、检索 | 业务逻辑下探到这里 |

### Harness 的边界

Harness 对 App 层提供**干净的接口**：

```java
// App 层只看到"问诊服务"，不暴露 Agent 细节
@RestController
public class ConsultationController {
    @Autowired
    private ConsultationService consultationService; // App 层

    @PostMapping("/consult")
    public ApiResponse<Map> consult(@RequestBody ConsultRequest req) {
        // 简单调用，不知道内部有几个 Agent 在协作
        return consultationService.consult(req);
    }
}
```

Harness 对基础设施层通过**接口抽象**，不直接依赖实现：

```java
// Harness 定义检索接口，具体实现由基础设施提供
public interface RetrievalService {
    List<RetrievalResult> search(String query, List<String> keywords);
}

// EasySearchService、QdrantService 实现这个接口
// 但 Harness 只依赖接口，不绑定具体实现
```

---

## 三、Agent 架构：Harness 的核心

### 1. Supervisor 模式

```
LeadAgent（SupervisorAgent）：
  ├── mainAgent (ReactAgent) - 意图分析、关键词提取、查询改写
  │   └── 输出: intent, keywords, entities, rewritten_query → OverAllState
  │
  ├── IntentRoutingAction - Java 硬编码路由（无 LLM 消耗）
  │   └── 读取 state["intent"]，路由到对应 SubAgent
  │
  └── SubAgent 并行注册
      ├── analysis  - 意图分析（IntentAnalysisSubAgent）
      ├── drug      - 药品查询（DrugSubAgent）
      ├── symptom   - 症状分析（SymptomSubAgent）
      └── report    - 报告生成（ReportSubAgent）

SupervisorAgent.invoke(inputs) → OverAllState
  └── 自动路由：IntentRoutingAction 根据 intent 字符串匹配 SubAgent
```

### 2. SymptomSubAgent 的 StateGraph 设计

最能体现 Harness 控制逻辑的例子：

```java
// SymptomStateGraph.run() 伪代码
while (!responseReady && !maxIterationsReached()) {
    currentState = EXTRACT.apply(currentState);     // LLM 判断信息是否够
    switch (currentState.getAction()) {
        case "diagnose"  → currentState = DIAGNOSE.apply(currentState); break;
        case "ask"        → currentState = ASK.apply(currentState);       break;
        case "cannot_handle" → currentState = CANNOT_HANDLE.apply(currentState); break;
    }
}
```

**不是线性流程，是状态机**——根据 LLM 的判断动态路由，Harness 负责循环控制和状态流转。

### 3. 中间件 Pipeline

Harness 的 Agent 执行支持 6 个钩子点：

```
before_agent  →  Agent 启动前（同步）
     ↓
before_model  →  每次 LLM 调用前（异步，可修改 messages）
     ↓
wrap_model_call  →  包裹 LLM 调用（可短路返回缓存）
     ↓
after_model   →  LLM 响应后（异步，聚合 state updates）
     ↓
after_agent   →  Agent 完成后（逆序执行）
     ↓
on_error      →  出错时统一处理
```

中间件按 `order` 数值排序执行，数值越小越先执行：

| 顺序 | 中间件 | 职责 | 钩子 |
|------|--------|------|------|
| 1 | **ThreadDataMiddleware** | 初始化线程上下文（session_id, user_id） | before_agent |
| 2 | **CompressionMiddleware** | 对话压缩，控制 context 长度 | before_agent |
| 3 | **QueryPreprocessingMiddleware** | 查询清洗、改写、归一化 | before_agent |
| 4 | **LimitMiddleware** | 限流（token/请求频率） | before_agent |
| 5 | **PIIMiddleware** | 隐私脱敏（手机号/身份证/姓名打码） | before_agent |
| 6 | **AuditMiddleware** | 合规审核，违规直接熔断 | before_agent |
| 7 | **SandboxMiddleware** | 沙箱隔离，安全执行 | before_agent |
| 8 | **LogMiddleware** | 请求/响应日志记录 | before_agent + after_agent |
| 9 | **EvaluationMiddleware** | 性能计时、token 统计、发布评估任务 | before_agent → before_model → after_model → after_agent |

**说明**：所有中间件使用默认 `order=0`，实际顺序由 `MiddlewareRegistry.init()` 中的 `addIfPresent()` 调用顺序决定。

**中间件注册** (`MiddlewareRegistry`):

```java
addIfPresent(threadDataMiddleware);      // order: 0
addIfPresent(compressionMiddleware);      // order: 1
addIfPresent(queryPreprocessingMiddleware); // order: 2
addIfPresent(limitMiddleware);            // order: 3
addIfPresent(piiMiddleware);             // order: 4
addIfPresent(auditMiddleware);           // order: 5
addIfPresent(sandboxMiddleware);         // order: 6
addIfPresent(logMiddleware);              // order: 7
addIfPresent(evaluationMiddleware);     // order: 8
```

**好处：新增监控/限流/日志，不需要改 Agent 代码**，在 Registry 里配置即可。

---

## 四、技术栈

| 分类 | 技术 |
|------|------|
| 框架 | Spring Boot 3.2 + Spring AI 1.1.2 |
| Agent | Alibaba Cloud AI Agent Framework (SupervisorAgent + ReactAgent) |
| LLM | OpenAI-compatible API (MiniMax, Kimi, DeepSeek, Qwen, Local) |
| 数据库 | MySQL, PostgreSQL (Checkpoint), Neo4j |
| 搜索 | EasySearch (全文), Qdrant (向量) |
| 缓存 | Redis |
| HTTP | WebClient（统一 HTTP 客户端，无 SDK 依赖） |
| MCP | Tavily Web Search |

---

## 五、核心模块详解

### Agent 层 (`harness/agent/`)

- **LeadAgent** — 主控 Agent
  - `main_agent`: ReactAgent，负责意图分析、关键词提取、查询改写
  - `SupervisorAgent`: 任务路由
  - `PostgresSaver`: 状态持久化

- **SubAgent** — 子 Agent（继承 BaseAgentNode）
  - `DrugSubAgent`: 药品信息查询，Neo4j + EasySearch + MCP
  - `SymptomSubAgent`: 症状分析（StateGraph 流程）
  - `ReportSubAgent`: 报告生成，加载 medical-report skill
  - `IntentAnalysisSubAgent`: 意图分析
  - `EvaluationSubAgent`: 评估

### RAG 层 (`harness/rag/`)

```
retriever/
├── DialogueRetriever.java      # 对话检索
├── DrugRetriever.java         # 药品检索
├── SymptomRetriever.java      # 症状检索
├── MedicalRetrievalEnsemble.java   # 多检索器组合
└── MedicalRetrievalService.java    # 统一检索服务

service/
├── EasySearchService.java     # EasySearch（WebClient）
├── Neo4jService.java          # Neo4j 图数据库
└── QdrantService.java        # Qdrant 向量（WebClient）
```

### 中间件层 (`harness/middleware/`)

```
core/       # MiddlewarePipeline, MiddlewareRegistry, AgentInterceptor
agent/      # LogMiddleware, EvaluationMiddleware, QueryPreprocessingMiddleware
model/      # TokenMiddleware, CompressionMiddleware, PIIMiddleware, AuditMiddleware
tool/       # LimitMiddleware, SandboxMiddleware
```

### 评估模块 (`harness/evaluate/`)

- `BatchEvaluationRunner.java` — 批量评估
- `EvaluateMetrics.java` — LLM Judge
- `EvaluationStreamConsumer/Producer.java` — Redis Stream 数据流

### 压缩/记忆 (`harness/compress/`, `harness/memory/`)

- `LightSummaryMemory`, `MediumSummaryMemory` — 对话压缩
- `ShortTermMemory`, `UserMemory` — 记忆管理

### 领域实体 (`harness/domain/`)

日志实体（MySQL 持久化）：
- `LeadAgentCycleLogEntity` — Agent 周期日志
- `MiddlewareExecutionLogEntity` — 中间件执行日志
- `ToolExecutionLogEntity` — 工具调用日志
- `TokenRecordEntity` — Token 使用记录

---

## 六、第三方依赖

所有外部服务通过 **原生 HTTP**（WebClient）访问，不依赖官方 SDK。

### 基础设施

| 服务 | 容器镜像 | 端口 | 用途 |
|------|----------|------|------|
| MySQL | mysql:8.0 | 3306 | 业务数据持久化 |
| PostgreSQL | postgres:16 | 5432 | Checkpoint 持久化 |
| Neo4j | registry.cn-hangzhou.aliyuncs.com/july_young/cloud:neo4j__4_4 | 7474/7687 | 知识图谱 |
| Redis | redis:8 | 6379 | 缓存、Stream |
| EasySearch | registry.cn-hangzhou.aliyuncs.com/july_young/cloud:easysearch__1_15_4 | 9201 | 全文检索 |

### LLM / Embedding

| 服务 | 容器镜像 | 端口 | 用途 |
|------|----------|------|------|
| qwen3vl-full | ghcr.io/ggml-org/llama.cpp:full-cuda | 8020 | 本地多模态模型 |
| bge_embedding | vllm/vllm-openai:v0.19.0 | 8010 | Embedding（BGE） |
| tei_rerank | ghcr.io/huggingface/text-embeddings-inference:120-1.9 | 8011 | Rerank |
| qwen | vllm/vllm-openai:v0.19.0 | - | 本地推理 |

### 向量检索

| 服务 | 容器镜像 | 端口 | 用途 |
|------|----------|------|------|
| Qdrant | registry.cn-hangzhou.aliyuncs.com/july_young/cloud:qdrant__1_16_3 | 6333-6334 | 向量检索 |

---

## 七、LLM Provider

```java
LLMFactory.createChatModel("kimi")       // 月之暗面
LLMFactory.createChatModel("deepseek")  // 深度求索
LLMFactory.createChatModel("minimax")   // MiniMax
LLMFactory.createChatModel("local")     // 本地 Qwen3
LLMFactory.createChatModel("qwen")      // 阿里千问
```

每个 Provider 的配置对应 AppConfig 中独立字段，互不干扰。

---

## 八、Skill 系统

`src/main/resources/skills/medical-report/SKILL.md`

ReportSubAgent 启动时通过 `SkillManager.loadSkill("medical-report")` 加载，Agent 在生成报告时参考 Skill 定义的格式和流程。

---

## 九、MCP 配置

`src/main/resources/mcp_configs/tavily.json`

MCP 工具通过 `McpManager` 管理，Agent 执行时可调用 Tavily 联网搜索获取实时信息。

---

## 十、项目结构

```
src/main/java/com/yangzhicheng/medical/rob/
├── app/                    # 应用层
│   ├── controller/         # HTTP 入口
│   ├── service/            # 应用服务编排
│   ├── domain/             # 领域实体、Repository
│   └── exception/         # 应用异常
├── common/                 # 通用模块
│   └── config/            # 通用配置
├── harness/               # 领域核心（Harness）
│   ├── agent/             # Agent 编排
│   │   ├── lead/         # LeadAgent
│   │   └── sub/          # SubAgent
│   ├── checkpoint/         # 状态持久化
│   ├── compress/          # 对话压缩
│   ├── config/            # 配置类
│   ├── controller/        # Harness 日志
│   ├── domain/            # 领域实体、Repository
│   ├── evaluate/          # 评估
│   ├── exception/         # 领域异常
│   ├── infra/             # 基础设施
│   ├── llm/               # LLM 封装
│   ├── memory/             # 记忆管理
│   ├── middleware/        # 中间件
│   ├── rag/               # RAG
│   ├── service/            # Harness 服务
│   ├── state/             # 状态定义
│   ├── tools/             # 工具
│   └── utils/             # 工具类
└── RobApplication.java     # 启动类
```

---
 