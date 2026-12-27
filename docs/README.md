> 归属：[eucli-recycle 总入口](../README.md)

# `docs/`：专题文档索引

本目录收录 `eucli-recycle` 对外公开的设计规格与实测结论文档：

| 文档 | 干嘛的 | 什么时候翻阅 |
| --- | --- | --- |
| [实现规格说明 (`spec.md`)](./spec.md) | 完整产品定位、24 条底层铁律、命令契约与错误码设计 | 核对功能边界、参数约束或行为规范时 |
| [Windows Shell COM 实测结论 (`technical-findings.md`)](./technical-findings.md) | Windows 回收站 COM 接口（`IFileOperation` / `IShellFolder2`）实测验证记录（V1–V8） | 修改平台交互层或复核长路径防静默永久删除策略时 |
