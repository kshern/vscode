<!--
PR 指南（提交前请阅读并按需保留/勾选）：
- 与 `main` 同步并解决冲突
- 关联 Issue，提供清晰的变更说明与验证步骤
- 补充必要的测试与文档，确保 CI 可通过
-->

## 关联 Issue
- Fixes/Closes #

## 变更类型（多选）
- [ ] 修复 Bug
- [ ] 新功能 / 增量能力
- [ ] 重构 / 结构优化（无功能变化）
- [ ] 文档更新
- [ ] 性能优化
- [ ] 构建/脚本/基础设施

## 变更说明
- 背景与动机：
- 主要改动点：
- 影响范围（模块/层）：

## 验证与测试
- 本地验证步骤：
  - [ ] `npm ci`
  - [ ] `npm run compile` 或 `npm run watch`
  - [ ] 关键路径手测说明：
- 自动化测试：
  - [ ] 单元测试（Electron/Node/Browser）命令/范围：
  - [ ] 冒烟测试：`npm run smoketest`
  - [ ] 覆盖率（可选）：`scripts/test --coverage`

## 质量与边界检查
- [ ] Lint/Hygiene：`npm run hygiene && npm run eslint && npm run stylelint`
- [ ] 分层合法性：`npm run valid-layers-check`
- [ ] 安全类型检查：`npm run tsec-compile-check`
- [ ] TS 严格检查：`npm run compile-check-ts-native`
- [ ] 运行时目标正确（common/browser/node/electron-*/worker）

## 截图/录屏（UI 变更必填）

## 兼容性与风险
- 破坏性变更：是 / 否（如为“是”，请给出迁移指南）
- 回滚策略与开关：
- 性能/安全考量：

## 其他
- 需要评审关注的重点：
- 文档同步（README/内联注释/扩展说明）：

<!-- 感谢贡献！请确保已通过自检清单并关联 Issue。 -->

