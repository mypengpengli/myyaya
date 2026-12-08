# 继续开发与环境交接

当前源码2.1.224；先读[进度与待验证项](STATUS.md)、[架构](ARCHITECTURE.md)与[导航集中验收](NAVIGATION.md)。不要按旧版本日报重新开发已实现功能，也不要把构建通过当作现场通过。

常用检查：`pnpm exec tsc --noEmit`、`pnpm test`、`pnpm run navigation:home-test`、`pnpm run voice:turn-test`。完整CI定义见[工作流](../.github/workflows/source-checks.yml)，原生构建以[BUILDING](../mobile/BUILDING.md)及仓库脚本为准。

## 新电脑准备

```powershell
git clone https://github.com/mypengpengli/myyaya.git
cd myyaya
git pull --ff-only
cd mobile
corepack enable
corepack pnpm install --frozen-lockfile --ignore-scripts
corepack pnpm exec tsc --noEmit
node scripts/pi-companion-behavior.test.mjs
node scripts/companion-dialogue-behavior.test.mjs
node scripts/companion-artifacts-behavior.test.mjs
node scripts/media-jobs-behavior.test.mjs
node scripts/agnes-protocol-behavior.test.mjs
```

Node 建议 24.12 或兼容的新版本，pnpm 由 `packageManager` 固定。原生构建另外需要 JDK 17、Android SDK/build-tools 36、NDK 27.1.12297006、CMake 3.22.1。设置 `JAVA_HOME`、`ANDROID_HOME`，在手机打开 USB 调试并允许电脑授权。

Windows 从源码构建并存的开发包：

```powershell
.\scripts\build-hermes-apk.ps1 -Development
```

脚本会建立短的 ASCII 构建目录，开发包名为 `io.github.mypengpengli.myyaya.dev`，显示 `myyaya dev`。它不覆盖正式版，不是正式 OTA 包。输出是 `mobile/output/android/myyaya-companion-dev-arm64.apk`。

若代理导致 Node 的 Sherpa/中文模型下载超时，可用浏览器下载官方归档，并给脚本传入绝对路径：

- Sherpa：`https://github.com/deeeed/audiolab/releases/download/sherpa-onnx-prebuilt-v1.13.0/sherpa-onnx-binaries-1.13.0.zip`，使用 `-SherpaArchive`；脚本验证固定 SHA256 和归档路径。
- 中文模型：`https://alphacephei.com/vosk/models/vosk-model-small-cn-0.22.zip`，使用 `-ChineseModelArchive`；脚本继续验证原有 SHA256。

这些归档、SDK、构建缓存都没有提交仓库，新电脑需要重新准备或安全复制。

## 正式签名与配置

2026-10-28 已在当前 Windows 构建电脑确认原正式签名可用，密码由 Windows 凭据管理器读取；已用同一签名构建 153 并覆盖 152，保留应用数据。此前“当前电脑未找到”是上一执行环境的记录，已不适用于这台电脑。迁移到其他电脑时仍必须取回同一密钥和原密码，不能换签名或卸载用户现有应用来绕过。

正式构建沿用 `build-hermes-apk.ps1` 不带 `-Development`，要求原有 `MY_LOOI_RELEASE_*` 私有环境变量。Key、Hermes Token、签名和密码只通过安全方式迁移；仓库、交接文档及测试报告都不包含它们。手机上的安全存储也不会随 Git 自动迁移。
