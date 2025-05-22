# 开发工作流程指南

## 目录

- [分支策略](#分支策略)
- [环境说明](#环境说明)
- [开发流程](#开发流程)
- [CI/CD 流程](#cicd-流程)
- [最佳实践](#最佳实践)

## 分支策略

### 分支类型

- `main`: 生产环境分支，只接受 `release-*` 和 `hotfix-*` 分支的合并
- `develop`: 开发环境分支，接受所有 `feature-*` 分支的合并
- `feature-*`: 功能开发分支，从 `develop` 分支创建
- `release-*`: 发布分支，从 `develop` 分支创建，命名格式为 `release-YYYYMMDDHHmm`
- `hotfix-*`: 热修复分支，从 `main` 分支创建

### 分支流程图

```mermaid
graph TD
    A[feature branches] --> |PR & Merge| B[develop]
    B --> |Create| C[release-*]
    C --> |PR & Merge| D[main]
    E[hotfix-*] --> |PR & Merge| D
    D --> |Auto Deploy| F[Production]
    B --> |Auto Deploy| G[Development]
    C --> |Preview| H[Preview Environment]
```

## 环境说明

### 环境类型

1. **开发环境（Development）**

   - 分支：`develop`
   - 自动部署：当 PR 合并到 `develop` 时触发
   - URL：`https://develop.[domain]`

2. **预览环境（Preview）**

   - 分支：`release-*` 或 `hotfix-*`
   - 自动部署：当创建对应的 PR 时触发
   - URL：`https://[branch-name].[domain]`
   - 特点：PR 合并后自动清理

3. **生产环境（Production）**
   - 分支：`main`
   - 自动部署：当 PR 合并到 `main` 时触发
   - URL：`https://[domain]`

## 开发流程

### 功能开发流程

1. **创建功能分支**

```bash
# 更新开发分支
git checkout develop
git pull origin develop

# 创建功能分支
git checkout -b feature-name
```

2. **开发过程中保持分支最新**

```bash
# 在功能分支上
git fetch origin
git rebase origin/develop
```

3. **提交变更**

```bash
git add .
git commit -m "feat: 你的提交信息"
git push origin feature-name
```

4. **创建 Pull Request**

- 在 GitHub 上创建 PR：`feature-name` -> `develop`
- 等待 CI 检查和代码审查
- 使用 "Squash and merge" 进行合并

### 发布流程

1. **创建发布分支**

```bash
# 更新开发分支
git checkout develop
git pull origin develop

# 创建发布分支
git checkout -b release-YYYYMMDDHHmm
```

2. **创建发布 PR**

- 在 GitHub 上创建 PR：`release-*` -> `main`
- 系统自动创建预览环境
- 进行最终测试和验证
- 使用 "Squash and merge" 进行合并

### 热修复流程

1. **创建热修复分支**

```bash
# 更新主分支
git checkout main
git pull origin main

# 创建热修复分支
git checkout -b hotfix-name
```

2. **创建热修复 PR**

- 在 GitHub 上创建 PR：`hotfix-*` -> `main`
- 系统自动创建预览环境
- 进行紧急修复验证
- 使用 "Squash and merge" 进行合并

## CI/CD 流程

### 自动化流程图

```mermaid
graph TD
    A[PR Created] --> B{Branch Type?}
    B --> |release-* / hotfix-*| C[Create Preview Environment]
    B --> |feature-*| D[Run Tests & Checks]
    C --> E[Auto Deploy to Preview]
    D --> F[PR Review]
    F --> |Approved| G[Merge to develop]
    G --> H[Auto Deploy to Development]
    E --> I[PR Review]
    I --> |Approved| J[Merge to main]
    J --> K[Auto Deploy to Production]
    J --> L[Create Release]
    J --> M[Clean Preview Environment]
```

### 部署检查项

- 代码质量检查
- 单元测试
- 构建验证
- 依赖安全检查
- 代码审查通过
- 自动化测试通过

## 最佳实践

### Git 提交规范

- feat: 新功能
- fix: 修复问题
- docs: 文档变更
- style: 代码格式修改
- refactor: 代码重构
- test: 测试用例修改
- chore: 其他修改

### 代码审查清单

- [ ] 代码是否符合项目规范
- [ ] 是否包含必要的测试
- [ ] 是否有充分的文档说明
- [ ] 是否考虑了性能影响
- [ ] 是否有安全隐患
- [ ] 是否向后兼容

### 分支管理建议

1. **保持分支最新**

   - 经常与目标分支同步
   - 使用 rebase 而不是 merge
   - 解决冲突时保持谨慎

2. **提交信息规范**

   - 使用清晰的提交信息
   - 遵循提交信息规范
   - 适当使用 emoji 增加可读性

3. **PR 最佳实践**
   - 保持 PR 规模适中
   - 提供清晰的 PR 描述
   - 及时响应审查意见
   - 合并前确保 CI 通过

### 环境管理

1. **开发环境**

   - 用于日常开发测试
   - 自动部署最新代码
   - 可以频繁部署

2. **预览环境**

   - 用于发布前测试
   - 自动创建和清理
   - 独立的测试空间

3. **生产环境**
   - 严格的发布流程
   - 完整的测试验证
   - 自动化发布流程

## 常见问题解决

### 合并冲突处理

1. 保持分支最新
2. 使用适当的工具（如 VS Code）
3. 按照文件类型分类处理
4. 必要时寻求团队协助

### 部署问题处理

1. 检查构建日志
2. 验证环境配置
3. 确认依赖版本
4. 测试部署回滚
