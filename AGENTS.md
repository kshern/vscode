# Repository Guidelines

## 项目结构与模块组织

- `src/vs`: 核心 TypeScript 源码，按 common/browser/electron/main 等层分层；保持依赖自下而上。
- `extensions`: 内置扩展与其资源。
- `test`: 单元/集成/冒烟测试（unit, integration, smoke）。
- `build`: 构建脚本、检查器与工具。
- `scripts`: 启动与测试脚本（跨平台）。
- 其它: `resources` 静态资源、`cli` 与 `remote` 辅助模块。

## 构建、测试与本地运行

- 安装依赖: `npm ci`（使用锁定版本）。
- 增量编译: `npm run watch`；全量编译: `npm run compile`。
- 启动 Electron 开发版: `./scripts/code.sh`（Linux/macOS）或 `scripts\\code.bat`（Windows）。
- Web 形态: `./scripts/code-web` 或 `./scripts/code-server`。
- Lint/规范: `npm run eslint`、`npm run stylelint`、`npm run hygiene`。
- 关键检查: `npm run valid-layers-check`、`npm run tsec-compile-check`、`npm run monaco-compile-check`。
- 测试: 单元（Electron）`./scripts/test.sh`/`scripts\\test.bat`；浏览器单测 `npm run test-browser -- --browser chromium`；Node 单测 `npm run test-node`；冒烟 `npm run smoketest`。覆盖率: `scripts\\test --coverage`。

## 编码风格与命名

- 缩进: 默认 Tab；YAML 与 `package.json` 使用 2 空格（见 `.editorconfig`）。
- TypeScript/ESM；类用 PascalCase，变量/函数 camelCase，常量 UPPER_CASE。
- 文件命名: `lowerCamelCase.ts`；测试以 `.test.ts` 结尾；路径遵循 `vs/*` 分层，禁止越层依赖。

## 模块命名与依赖边界（示例）

- 分层规则: `vs/base`（最底层，零上层依赖）→ `vs/platform`（服务接口与实现，依赖 base）→ `vs/editor`（依赖 base/platform，禁止依赖 workbench）→ `vs/workbench`（可依赖前述层）。
- 运行时后缀: `common`（无运行时）、`browser`（DOM）、`node`、`electron-main`、`electron-sandbox`、`worker`。只在同等或更低运行时依赖。
- 服务命名: 接口 `I<X>Service`，实现 `<X>Service`；在 `platform/*` 暴露接口与 DI token，在 `browser/node/electron-*` 放实现。
- 导入规范: 优先使用 `vs/...` 别名导入；严禁相对路径逃逸到越层目录；跨层需求先抽象到 `platform`。

## 测试指南

- 框架: Mocha（unit/node）+ Playwright（browser）。
- 位置: `test/unit|integration|smoke`；按模块分目录，文件名 `*.test.ts`。
- 运行子集: 使用 `--glob` 或 `--run` 指定。

## 提交与 Pull Request

- 提交信息: 简洁祈使句，前缀模块名（示例: `editor: fix cursor selection...`）。
- PR 要求: 关联 Issue（如 `Fixes #123`），描述变更与测试方法，必要时附截图/录屏；与 `main` 同步，确保 CI 通过；如影响文档请同步更新。
- 提交前自检: `npm run hygiene && npm run eslint && npm run compile-check-ts-native`。

## 安全与环境

- Node 版本: 见 `.nvmrc`（当前 `22.20.0`）；使用 `npm ci` 与 `package-lock.json`；Electron 构建相关配置见 `.npmrc`。
- 不新增未审查依赖；避免跨层引用与任何绕过 `tsec` 的写法。
