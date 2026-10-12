# WorkGuide 技术文档

欢迎访问项目技术知识库。

## 文档导航

- [[快速开始]]
- [[系统架构]]
- [[部署指南]]
- [[开发规范]]
- [[常见问题]]


## 系统模块抽象图
```mermaid
flowchart TD
    %% ================= 模块定义与边界 =================
    
    subgraph Sources["【抽象模块 1】各个系统分散的文档 (异构源)"]
        S1["SAP ERP<br/>(财务/供应链/ME22N等)"]:::sourceStyle
        S2["CRM 销售系统<br/>(线索/商机/合同流转)"]:::sourceStyle
        S3["OA 协同办公<br/>(差旅报销/假期规章)"]:::sourceStyle
        S4["飞书知识库/本地文件<br/>(导出PDF规章/历史手册)"]:::sourceStyle
    end

    subgraph Connectors["【抽象模块 2】文档连接器与解析通道 (Ingestion)"]
        C1["多源拉取与防重校验<br/>(SHA-256 原件哈希指纹)"]:::connectorStyle
        C2["Docling 工业级深度版面解析<br/>(目录树抽取 TOC & UI插图标注)"]:::connectorStyle
        C3["文档画像抽取器<br/>(业务摘要 & 核心交易码 exact_terms)"]:::connectorStyle
    end

    subgraph SchemaHub["【抽象模块 3】统一文档协议与目录中枢 (Document Schema)"]
        D1[("统一文档实体关系模型<br/>System -> Document -> DocVersion -> Chunk")]:::schemaStyle
        D2["四维正交状态隔离<br/>lifecycle / verification / qa_review / index_status"]:::schemaStyle
    end

    subgraph OrchestratorLayer["【抽象模块 4】接入网关与编排大脑 (LangGraph Orchestrator)"]
        G1["安全网关与鉴权<br/>(PyCasbin 租户与权限硬前置)"]:::brainStyle
        G2["Task Router 多任务识别<br/>(子句防漏查 tasks[] & 软硬约束分离)"]:::brainStyle
        G3["LangGraph StateGraph 编排中枢<br/>(统一决策 / 扩检预算控制 / 部分交付)"]:::brainStyle
    end

    subgraph RetrievalPipeline["【抽象模块 5】分层检索与证据核验流水线 (L0 ~ L3)"]
        L0["L0: 审核答案门控 (Verified QA)<br/>人工批准高频 FAQ / 五重安全 Gate"]:::pipeStyle
        L1["L1: 检索文档 (Document Discovery)<br/>OpenSearch 原生 RRF (BM25 + 向量 + 交易码绝对置顶)"]:::pipeStyle
        L2["L2: 检索页面 (Page Navigation)<br/>Docling PageIndex 目录树下钻 + 真实物理页码与BBox"]:::pipeStyle
        L3["L3: 证据核验 (Evidence Checker)<br/>R1~R8 程序硬规则先行 + 模型多模态因果蕴含"]:::pipeStyle
    end

    subgraph FeedbackLayer["【抽象模块 6】纠错、人工接管与演化闭环 (L4 Solve & Evolve)"]
        F1{"根因严格二分法"}:::evolveStyle
        F2["手册过期/缺失 (Content Gap)<br/>派发知识库维护工单"]:::evolveStyle
        F3["检索误判 (Retrieval Error)<br/>生成待审纠偏规则 OverrideRule"]:::evolveStyle
        F4["人工工单接管 (HandoffPackage)<br/>携带完整 Trace / 专家原会话解答"]:::evolveStyle
        F5["知识库持续演化<br/>审核入库 + 防回归测试集校验"]:::evolveStyle
    end

    %% ================= 链路流转关系 =================
    Sources -->|物理文件拉取| Connectors
    Connectors -->|结构化清洗与指纹绑定| SchemaHub
    SchemaHub -.->|只读检索投影构建| L1
    SchemaHub -.->|目录树与切片索引| L2

    User(["员工业务请求与截图"]):::userStyle --> G1
    G1 --> G2
    G2 --> G3

    G3 -->|问答意图| L0
    L0 -->|Gate 通过| Deliver(["组装结构化高可信答案"]):::userStyle
    L0 -->|未命中 / Gate 拦截| L1

    G3 -->|找手册/对比意图| L1
    L1 -->|仅找手册清单| Deliver
    L1 -->|需要文内证据| L2

    L2 -->|提取上下文片段与真实页码| L3
    L3 -->|证据充分且核验通过| Deliver
    L3 -->|证据不足且有预算| G3
    L3 -->|证据冲突 / 预算耗尽 / 报错| FeedbackLayer

    FeedbackLayer --> F1
    F1 -->|内容过期| F2
    F1 -->|召回错误| F3
    F1 -->|无法解决/需要人工| F4
    F3 --> F5
    F4 -->|专家解答沉淀| L0

    %% ================= 模块配色定义 =================
    classDef userStyle fill:#FDE68A,stroke:#B45309,color:#78350F,stroke-width:2px;
    classDef sourceStyle fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:1.5px;
    classDef connectorStyle fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px;
    classDef schemaStyle fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:1.5px;
    classDef brainStyle fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px;
    classDef pipeStyle fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:1.5px;
    classDef evolveStyle fill:#FFE4E6,stroke:#E11D48,color:#881337,stroke-width:1.5px;
```

## 联系我们