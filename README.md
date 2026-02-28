graph TB
    subgraph 接入层
        A[API Gateway] --> B[WebSocket服务]
        A --> C[会话管理器]
    end

    subgraph 解析与生成层
        D[自然语言理解] --> E[Schema链接]
        E --> F[语义解析与SQL生成]
        F --> G[验证与优化]
    end

    subgraph 执行与反馈层
        H[数据库连接池] --> I[结果格式化]
        I --> J[用户反馈收集]
    end

    subgraph 数据与知识层
        K[(元数据存储)]
        L[(样本库)]
        M[模型仓库]
        N[同义词词典]
    end

    A --> D
    C --> D
    G --> H
    J --> L
    D <--> K
    E <--> K
    F <--> M
    E <--> N
    F <--> L
    G --> K
    H --> 数据库[(目标数据库)]
