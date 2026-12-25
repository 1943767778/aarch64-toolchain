# aarch64-toolchain

aarch64 (ARM64, musl/Alpine) 工具链整合包的发布仓库。

所有组件均为真正的 aarch64 版本，详见 Release 内的压缩包及 README.md：
- LLVM 23.1.2 Linux-ARM64
- Eclipse Temurin JDK 21.0.9+10 (aarch64 alpine-linux)
- Android SDK 37.0.0 (aarch64-linux-musl)
- Android NDK r27c (aarch64-linux-musl)
- Alpine 工具：clang / clang++ 16.0.6、ninja 1.13.2、make 4.4.1、OpenJDK 17.0.21.1_p2

因 GitHub Release 单资产上限 2 GiB，压缩包分为多个分卷，请用 join.sh 合并后解压。
