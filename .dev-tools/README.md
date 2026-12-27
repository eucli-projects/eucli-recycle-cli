> 归属：[仓库总入口](../README.md)

# `.dev-tools`：开发工具与治理隔离区

本目录为叠加自 `eucli-test-base@0.8.0` 的独立纯标准库 Go 模块（零第三方依赖），与 Rust 产品源码及正式发版链路物理隔离。产品代码禁止导入本目录；同级 `cmd/*` 工具禁止互相导入，公共能力全部沉淀在 [common/](common/README.md)。

## 目录导航

| 模块 / 命令 | 干嘛的 | 什么时候用 |
| --- | --- | --- |
| [common/](common/README.md) | 零依赖公共底座（自隔离、进程树、造数引擎、CI 路由、动作调度与预览原语） | 新增或扩展验证原子与业务造数主题时 |
| [cmd/run-actions/](cmd/run-actions/README.md) | 跨平台读取 `eucli-run.json` 顺序编排薄封装动作 | 本地或云端 CI 触发组合验证入口时 |
| [cmd/ci-route/](cmd/ci-route/README.md) | 将重型验证默认路由到云端 CI 并保留离线本地兜底 | 触发 `verify-all` / `verify-instances` 时 |
| [cmd/eucli-testdata/](cmd/eucli-testdata/README.md) | 测试数据即代码命令行工具（`list` / `generate` / `clean`） | 外部目录注入确定性隔离数据时 |
| [cmd/verify-doc-check/](cmd/verify-doc-check/README.md) | `edm` 严格一跳文档体检原子与双项负向反证 | 验证文档树零死链与一跳直达时 |
| [cmd/verify-secret-scan/](cmd/verify-secret-scan/README.md) | `gitleaks` 三模式脱敏密钥扫描原子与陷阱反证 | 验证工作区、暂存区与全历史零凭据泄露时 |
| [cmd/verify-static-lint/](cmd/verify-static-lint/README.md) | `gofmt` + `go vet` + `golangci-lint` 静态代码检查原子 | 验证 `.dev-tools` Go 模块静态门禁时 |
| [cmd/verify-ssot/](cmd/verify-ssot/README.md) | 跨清单版本一致性通用基线与单一事实源按仓定制引导原子 | 校验清单版本单一事实源并核查跨边界一致性时 |
| [cmd/verify-lint-baseline/](cmd/verify-lint-baseline/README.md) | 递归多栈（含 Rust `Cargo.toml` `LINT-09`）严格 Lint 配置基线与定制引导原子 | 核对 `Cargo.toml` `[lints.clippy]` 严格基线时 |
| [cmd/verify-timeout-baseline/](cmd/verify-timeout-baseline/README.md) | 全仓 Go 与 JS/TS 一刀切硬编码超时基线（`AP-01`）与定制引导原子 | 拦截裸写硬编码超时字面量并核查超时与活性管理时 |
| [cmd/verify-test-system/](cmd/verify-test-system/README.md) | 测试与治理体系合规元自检原子（含 `CI-01`/`CI-02`、`SIZE-01` 与 `TPL-01`） | 校验仓库测试体系自身是否遵守全部硬规范时 |
| [cmd/verify-isolation/](cmd/verify-isolation/README.md) | 自隔离会话、并发、锁/端口冲突与进程树清零验收原子 | 校验隔离底座与零污染承诺时 |
| [cmd/verify-testdata/](cmd/verify-testdata/README.md) | 造数确定性指纹、防重追加、路径守卫与清理验收原子 | 校验测试数据生成器全生命周期契约时 |
| [cmd/verify-repro-build/](cmd/verify-repro-build/README.md) | 双目录独立缓存逐字节 SHA-256 可复现构建验收原子 | 校验构建参数可复现性与工作区零污染时 |
| [cmd/verify-benchmark/](cmd/verify-benchmark/README.md) | 预热多轮中位数/P95 与基线回归性能验收原子 | 验证绝对耗时上限或防止性能静默退化时 |

## 按仓定制占位入口

结合本仓纯离线 Windows Rust CLI 形态，保留以下 5 颗适用占位入口（通过 `verify-placeholders` 接入 `verify-instances-local`，均支持 `--json`），其余前端/服务/插件/子进程类占位已按需裁剪：

| 占位入口 | 对应场景 |
| --- | --- |
| [cmd/verify-functional/](cmd/verify-functional/README.md) | 功能正确性与属性/模糊测试扩展（现有 R01–R24 与 S01–S08 集成测试由 `cargo test` 承接） |
| [cmd/verify-data-migration/](cmd/verify-data-migration/README.md) | `config.toml` 配置 schema 跨版本演进与损坏恢复安全 |
| [cmd/verify-security-policy/](cmd/verify-security-policy/README.md) | 路径安全门禁、黑名单保护与防绕过策略深化验证 |
| [cmd/verify-build-cache/](cmd/verify-build-cache/README.md) | CI 与 Release 工作流 Rust/Go 缓存键同仓互通核验 |
| [cmd/verify-path-centralization/](cmd/verify-path-centralization/README.md) | 配置文件路径与内置硬保护路径函数化归口核验 |

## 自测

```text
go -C .dev-tools test -count=1 ./...
```
