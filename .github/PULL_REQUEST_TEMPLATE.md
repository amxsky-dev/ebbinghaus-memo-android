## 变更说明

<!-- 简述本次改动及关联 Issue，例如 Closes #123 -->

## 变更类型

- [ ] Bug 修复
- [ ] 新功能
- [ ] 文档 / 配置
- [ ] 重构或性能优化

## 涉及模块

- [ ] 领域与调度 (`core/`)
- [ ] 应用界面与数据 (`app/`)
- [ ] Baseline Profile / 构建脚本 (`baselineprofile/`, `*.gradle.kts`)
- [ ] 文档 / CI (`.github/`, `design/`, `README.md`)

## 自检清单

- [ ] 已执行 `./gradlew :app:assembleDebug :app:testDebugUnitTest :core:test` 并通过
- [ ] 新增/修改的调度逻辑已补充 `core` 纯 JVM 单元测试
- [ ] 不涉及硬编码本机路径或个人数据
- [ ] 数据库结构变更已包含 Room 迁移与相应契约测试
