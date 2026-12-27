# eucli-recycle

Windows 系统回收站的命令行入口。只做三件事：`put`（送进回收站）、`list`（查看回收站）、`restore`（从回收站放回原处）。

> 完整设计规格与 24 条底层铁律见 [docs/spec.md](docs/spec.md)；Windows Shell COM 实测结论见 [docs/technical-findings.md](docs/technical-findings.md)。

## 核心定位

- **永不永久删除**：代码中不存在任何永久删除路径；目标进不了回收站时原样留存并报错退出。
- **永不清空回收站**：不提供 `empty` / `clear` / `purge` 等任何清空入口。
- **不管理回收站容量**：不检查满不满、不提示清理、不自动清理。
- **无弹窗、无交互**：不弹窗确认、不读取 stdin，适合脚本与自动化场景。
- **只收盘符绝对路径**：拒绝相对路径、`.`、`..`、通配符、8.3 短名、数据流、设备路径与 UNC 路径。
- **不兼容 `rm` 参数风格**：`-f`、`-rf`、`-i`、`-v` 等一律直接报错退出。

## 支持平台（v1）

- Windows 10 / 11 x64（Rust MSVC 工具链）

## 构建与测试

```powershell
# 编译发布版本
cargo build --release

# 运行全部 24 条铁律、2 个跨切面约束与 8 个场景集成测试（Windows）
cargo test

# 运行统一快速治理与单元自检（静态门禁 + 元自检 + Go 底座单测 + Rust 跨平台单测）
go -C .dev-tools run ./cmd/run-actions --root .. verify-fast

# 运行离线全量底座验收（或经 verify-all 默认路由云端 CI）
go -C .dev-tools run ./cmd/run-actions --root .. verify-all-local
```

## 发布（Release）

- **默认方式（云端发布）**：在 GitHub Actions 手动触发 [`.github/workflows/release.yml`](.github/workflows/release.yml)（例如 `gh workflow run release.yml -f dry_run=true` 预演，`gh workflow run release.yml` 正式发布）。底层调用 Layer-2 领域发布仓 `eucli-projects/eucli-cli-release-workflows/.github/workflows/release-cli.yml@main`（运行时动态拼接 Layer-1 纯核 `eucli-projects/release-workflows`），成品发布到本仓 GitHub Releases 并原子更新 `eucli-projects/eucli-cli-release` 的 `catalog.json`；组织公开仓自动继承 `INDEX_REPO_TOKEN`。
- **可选方式（本地发布）**：仅在明确要求本地执行时，使用同一套零依赖 Layer-2 领域引擎 `eucli-projects/eucli-cli-release-workflows`（`node <eucli-cli-release-workflows>/bin/cli-release.mjs --core <release-workflows> --repo . ...`，运行时拼接 Layer-1 纯核 `eucli-projects/release-workflows`），不使用已退役的旧版外部发布 CLI。

## 用法示例

### 送进回收站 (`put`)

```powershell
# 送进普通文件
eucli-recycle put E:\work\temp.log

# 送进目录（必须显式声明 --dir）
eucli-recycle put --dir E:\work\build

# 仅检查不执行（dry-run）
eucli-recycle put --dry-run --format json E:\work\temp.log

# 指定自定义黑名单配置
eucli-recycle put --config E:\work\recycle.toml E:\work\temp.log
```

### 查看回收站 (`list`)

```powershell
# 查看最近 20 条
eucli-recycle list --limit 20

# 按原目录与文件名子串筛选并输出 JSON
eucli-recycle list --from E:\work --name report --format json

# 按删除时间筛选
eucli-recycle list --after 2026-11-23 --before 2026-11-23T23:59:59
```

### 恢复条目 (`restore`)

```powershell
# 按 list 输出的 16 位十六进制 trash_id 精确恢复（绝不覆盖已有文件）
eucli-recycle restore 8f3a1c2e90ab12cd

# JSON 格式输出
eucli-recycle restore --format json 8f3a1c2e90ab12cd
```

### 帮助与版本

```powershell
eucli-recycle --version
eucli-recycle --help
eucli-recycle help put
eucli-recycle help list
eucli-recycle help restore
```

## 配置文件

默认位置：`%APPDATA%\eucli-recycle\config.toml`（每次调用重新读取并校验，改完立即生效）。

```toml
schema = 1

# 只保护自身：对象本身不能扔，里面的内容可以扔
[protect.self]
paths = [
  "C:\\Users\\your-user",
]

# 保护整片：对象本身及里面所有内容都不能扔
[protect.tree]
paths = [
  "E:\\work\\important",
]
```

## 退出码

| 退出码 | 含义 |
|---|---|
| `0` | 全部成功（或 `--dry-run` 下全部 `planned`） |
| `1` | 用法、参数、配置错误或目标数超过 1000 |
| `2` | 被规矩拦下（未执行任何修改） |
| `3` | 执行阶段发生失败 |
| `4` | 结果无法确认（存在 `unknown` 且无 `failed`） |

## 完整总目录

### 一、专题文档（[文档总索引](docs/README.md)）

| 章节 | 干嘛的 | 什么时候翻阅 |
| --- | --- | --- |
| [实现规格说明 (`docs/spec.md`)](docs/spec.md) | 完整产品定位、24 条底层铁律、命令契约与错误码设计 | 核对功能边界、参数约束或行为规范时 |
| [Windows Shell COM 实测结论 (`docs/technical-findings.md`)](docs/technical-findings.md) | Windows Shell COM 实测结论与防静默永久删除验证记录（V1–V8） | 修改平台交互层或复核长路径保护策略时 |

### 二、开发与治理底座（[开发工具总索引](.dev-tools/README.md)）

| 模块 / 工具 | 干嘛的 | 什么时候翻阅 |
| --- | --- | --- |
| [共享支撑底座 (`common/`)](.dev-tools/common/README.md) | 零依赖公共支撑：自隔离会话、进程树回收、哨兵目录、零污染守卫、造数引擎、CI 路由与预览原语 | 扩展新验证原子、接入造数主题或编写隔离工具时 |
| [跨平台动作执行器 (`run-actions`)](.dev-tools/cmd/run-actions/README.md) | 读取 `eucli-run.json` 顺序编排薄封装动作，防循环依赖并跨平台透传退出码 | 维护组合验证入口或排查动作串行调度时 |
| [云端 CI 路由器 (`ci-route`)](.dev-tools/cmd/ci-route/README.md) | 将 `verify-all` / `verify-instances` 默认路由到 GitHub Actions 云端 CI 并保留 `*-local` 兜底 | 调整云端验证路由、排查未推送拦截或离线兜底时 |
| [测试数据生成器 (`eucli-testdata`)](.dev-tools/cmd/eucli-testdata/README.md) | 测试数据即代码：必备基底 + 主题原子 + 预设，外部目录注入与安全回收 | 生成确定性隔离数据或排查目标目录守卫时 |

### 三、独立验证原子（均可独立直调且自带负向反证）

| 验证原子 | 干嘛的 | 覆盖边界 |
| --- | --- | --- |
| [静态文档体检 (`verify-doc-check`)](.dev-tools/cmd/verify-doc-check/README.md) | 封装无状态 `edm` 执行严格文档与一跳直达门禁 | 死链、野文档、一跳深度超限与隔离负向反证 |
| [静态密钥扫描 (`verify-secret-scan`)](.dev-tools/cmd/verify-secret-scan/README.md) | 封装 `gitleaks` 执行工作区/暂存区/全量历史脱敏扫描 | `.gitleaks.toml` 官方规则继承校验与陷阱反证 |
| [静态代码检查 (`verify-static-lint`)](.dev-tools/cmd/verify-static-lint/README.md) | 执行 `gofmt`、`go vet` 与 `golangci-lint` 静态门禁 | `.dev-tools` Go 模块的编译/类型/Lint 门禁 |
| [单一事实源基线 (`verify-ssot`)](.dev-tools/cmd/verify-ssot/README.md) | 跨清单版本一致性通用基线与单一事实源按仓定制引导 | 清单版本漂移拦截与 `template_baseline` 定制引导 |
| [多栈 Lint 配置基线 (`verify-lint-baseline`)](.dev-tools/cmd/verify-lint-baseline/README.md) | 递归扫描并核对 Rust `Cargo.toml` 严格 Clippy 基线（`LINT-09`） | `[lints.clippy]` 反敷衍与复杂度规则门禁 |
| [硬编码超时反模式基线 (`verify-timeout-baseline`)](.dev-tools/cmd/verify-timeout-baseline/README.md) | 全仓扫描 Go 与 JS/TS 裸写硬编码超时（`AP-01`）与定制引导 | 裸写字面量超时拦截与超时/活性管理核查清单 |
| [测试体系元自检 (`verify-test-system`)](.dev-tools/cmd/verify-test-system/README.md) | 校验仓库测试与治理体系自身合规性 | 导入隔离、`CI-01`/`CI-02`、`SIZE-01`、`TPL-01`、文档一跳与洁净度 |
| [隔离与进程树自检 (`verify-isolation`)](.dev-tools/cmd/verify-isolation/README.md) | 验证多实例隔离、锁/端口冲突与进程树清零契约 | 隔离会话、并发与零污染不变量 |
| [测试数据端到端验收 (`verify-testdata`)](.dev-tools/cmd/verify-testdata/README.md) | 校验 `eucli-testdata` 全生命周期与确定性指纹契约 | 逐字节确定性、防重追加、路径守卫与安全清理 |
| [可复现构建验收 (`verify-repro-build`)](.dev-tools/cmd/verify-repro-build/README.md) | 双独立临时目录与独立缓存下核验产物逐字节一致 | 可复现构建与工作区零污染 |
| [性能基准验收 (`verify-benchmark`)](.dev-tools/cmd/verify-benchmark/README.md) | 预热加多轮采样的中位数/P95 性能门禁原子 | 绝对耗时上限与基线 JSON 回归退化门禁 |

### 四、按仓定制占位入口（适配纯离线 Rust CLI）

| 占位入口 | 对应场景 | 处理方式 |
| --- | --- | --- |
| [功能正确性 (`verify-functional`)](.dev-tools/cmd/verify-functional/README.md) | 业务契约与属性/模糊测试扩展（基础 R01–R24 / S01–S08 已由 `cargo test` 承接） | 运行查看指引；补齐属性/模糊测试后摘牌 |
| [数据迁移与恢复 (`verify-data-migration`)](.dev-tools/cmd/verify-data-migration/README.md) | `config.toml` 配置 schema 跨版本升级与损坏恢复 | 运行查看指引；随 schema 演进补齐实测后摘牌 |
| [安全策略判定 (`verify-security-policy`)](.dev-tools/cmd/verify-security-policy/README.md) | 路径门禁、黑名单保护与防绕过策略深化验证 | 运行查看指引；补充深化绕过语料后摘牌 |
| [云端构建缓存互通 (`verify-build-cache`)](.dev-tools/cmd/verify-build-cache/README.md) | 核对日常 CI 与发版流的 Rust/Go 缓存配置互通 | 运行查看指引；固化缓存校验后摘牌 |
| [路径与文件名函数化归口 (`verify-path-centralization`)](.dev-tools/cmd/verify-path-centralization/README.md) | 配置文件路径与内置硬保护路径函数化归口核验 | 运行查看指引；固化路径归口门禁后摘牌 |
