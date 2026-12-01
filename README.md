# codex on iPad4 (armv7s iOS 10.3.3) — 暂缓

[OpenAI Codex CLI](https://github.com/openai/codex)（Rust agent）交叉编译到
iPad4 的移植项目。**状态：移植可行性已实证，暂缓于构建资源**（见下）。

## 已实证的可行性（2026-12-01/02）

- codex-rs workspace 的 **830/831 个编译单元在 armv7s-apple-ios 上编译通过**
  （含全部 C 库：aws-lc、ring、tree-sitter、serial2）
- 唯一剩余：`codex-core` 单 crate 的 rustc 内存峰值 **2.6G**，
  构建机 3G 物理内存 OOM（软件手段已穷尽：单线程 rustc、debuginfo=0、
  swappiness=100、7.9G swap）

## 恢复构建的三条路

1. **构建机加内存**（3G→8G）：补丁全部就位，`cargo check` 直接续跑
2. **GitHub Actions**（7G runner）：需打包 ios-tool 交叉工具链上传配置 CI
3. 换构建机

## 本仓库内容

```
patches/codex-rs/          codex-rs 源码修改副本（Cargo.toml 本地化、time_t 32 位修复）
patches/registry/          registry 依赖的源码补丁（4 个，见其 README.md）
docs/gitfetch-revs.txt     8 个本地化 git 依赖的锁定 commit
scripts/ios-link.sh        rustc→ld64 链接驱动（复用 herdr-ipad 同款）
```

`codex-src/`（上游源码 + gitfetch/ 依赖快照，gitignored）重建方式：
clone openai/codex，套 `patches/codex-rs/` 覆盖对应文件，按
`docs/gitfetch-revs.txt` 浅克隆 8 个依赖仓库到 `gitfetch/` 并做脱籍
（各成员 Cargo.toml 追加空 `[workspace]` + 继承展开，细节见 git log）。

## 补丁清单（codex-rs 源码）

1. **依赖本地化**：8 个 git 依赖（mxc-sdk/sqlx×2/tungstenite×2/h3×2/
   rmcp/crossterm/nucleo）→ path 指向 `gitfetch/` 快照；`v8-poc`/
   `runfiles`/`code-mode-host` 从 workspace 剔除（实验性孤岛）
2. **exec-server time_t**：armv7s 的 libc `st_mtime/st_birthtime` 是 i32，
   上游假设 64 位 → `.into()` 修复（跨平台无损）
3. **arboard**：摘 `wayland-data-control` feature（iOS 无 wayland）
4. **mxc-sdk run 模块**：cfg 加 iOS（sandbox 执行器编译路径）

## registry 补丁（4 个，patches/registry/）

| crate | 原因 |
|---|---|
| aws-lc-sys | iOS 的 CommonRandom.h 需先 include CommonCryptor.h |
| serial2 | armv7s 的 IOCTL_IOSSIOSPEED 需 cast c_ulong（32 位 long） |
| pagable | 尺寸断言是 64 位专用（32 位布局不同，上游断言值本身就是错的） |
| rama-http | alpha.4 自身源码 bug（Box<str> 缺 .into()） |

## 环境变量（构建时）

```sh
export RUSTUP_TOOLCHAIN=nightly SDKROOT=$HOME/ios-tool/iPhoneOS10.3.sdk
export IPHONEOS_DEPLOYMENT_TARGET=10.3
export RUSTFLAGS="-C target-feature=-neon -C debuginfo=0 -Zthreads=1"
export CARGO_PROFILE_DEV_DEBUG=0 CARGO_BUILD_JOBS=1
# 3G 内存构建机：swappiness=100 + swap ≥4G 必备（codex-core 峰值 2.6G）
```

## 同期结论：JS 运行时路线判死

Claude Code/Gemini CLI 需要 Node 18+ 级运行时——bun（JSC 32 位已弃）、
deno（V8 iOS 层 aarch64-only）、Node 本体（nodejs-mobile 停在 Node 10/12）
在 armv7s 上全部不可行（硬件代差，详见 herdr-ipad 仓库 docs/herdr.md §14）。
**iPad4 的本地 agent 只能是 Rust 原生（codex）**——待构建资源到位即落地。
