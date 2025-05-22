```mermaid
graph LR
C[Release 分支] --> D[预发布环境部署]
D --> E{人工验收测试}
E -->|通过| F[创建正式 Release]
```