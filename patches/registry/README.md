# registry 源码补丁（armv7s-apple-ios）

应用方式：cargo 依赖解析后，把本目录对应文件 `cp` 覆盖
`~/.cargo/registry/src/<registry>/<crate-version>/` 下的同名文件，
然后 `touch` 该文件（触发重编）。

| crate | 补丁 | 原因 |
|---|---|---|
| aws-lc-sys-0.47.0 | ccrandomgeneratebytes.c | iOS 的 CommonRandom.h 需要先 include CommonCryptor.h（CCCryptorStatus 类型） |
| serial2-0.2.39 | apple.rs | armv7s 上 IOCTL_IOSSIOSPEED 需 cast 为 c_ulong（32 位 long） |
| pagable-0.4.2 | pagable_arc.rs | 尺寸断言是 64 位专用（32 位下 PagableArcInner 布局不同，断言值上游就是错的） |
| rama-http-0.3.0-alpha.4 | spec.rs | alpha.4 自身源码 bug（Unknown variant 的 Box<str> 缺 .into()） |

注意：`cargo update`/重装依赖会还原 registry 源——重编前需重新覆盖。
