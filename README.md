# recovery_for_Lokita

面向 Redmi Note 12 Turbo（codename marble）的 recovery，以 [skyward-marble](https://github.com/lingdiansr/skyward-marble) 为基底。

## 引用的代码来源

| 来源 | 作用 |
| --- | --- |
| [lingdiansr/skyward-marble](https://github.com/lingdiansr/skyward-marble)（Skyward recovery 的 marble 分支 fork） | 基底 recovery：Rust 实现、双系统、备份、文件管理、终端等全部框架 |
| Android AOSP **libsnapshot**（已随 marble 恢复环境内置，见 `crates/skyward-vab/src/snapshots.rs` 与 `merge.rs`） | A/B 快照合并引擎：同一套 libsnapshot 状态机（Merging → MergeNeedsReboot → 完成，取消快照）、`/metadata/ota/snapshots` COW 合并 |
| [android_device_xiaomi_marble-OFRP](https://github.com/Lokitla/android_device_xiaomi_marble-OFRP)（OFRP11） | 参考其「合并快照」功能语义。注：该仓库仅含设备树/预编译镜像/CI 配置，**不含 recovery 功能源码** |
| [OrangeFox-For-Marble](https://github.com/Lokitla/OrangeFox-For-Marble)（OFRP12） | 同上；12 未完全覆盖 11 的功能，故 11 单独列出 |

本仓库相对 skyward-marble 的改动（commit `6d27fd9` 起）：

- `crates/skyward-ui/src/app.rs`：新增 `Screen::Snapshots`；进入屏读取快照状态；`Confirm::Merge` 允许在「待合并」与「失败」状态启动合并（失败可续跑）；新增 `Confirm::ForceMerge` 与携带 force 参数的 `Effect::Merge(bool)`，无待合并更新时也可强制执行合并
- `crates/skyward-ui/src/pages.rs`：高级（Advanced）菜单新增「合并快照」入口；`snapshots()` 屏显示快照状态、滑动合并确认与警告、合并进度；「无更新」状态下新增红色「强制合并」滑条（附风险说明）；文件详情页为 `.sh` 新增「执行 .sh」行
- `crates/skyward-ui/src/search.rs`：搜索入口（关键词 merge/snapshot/hebing 等）
- `crates/skyward-ui/src/ui.rs`：`Effect::Merge(force)` 分流 kmsg（正常合并 / 未检测到更新而强制合并）；新增 `Effect::RunScriptFile`，向终端 shell 写入 `sh "路径/脚本.sh"` 自动执行

## 构建

CI 见 `.github/workflows/build.yml`：每次 push 运行 clippy + 单元测试，并为 devices/ 下每个设备构建 recovery 镜像；打 `v*` tag 时发布 release。
