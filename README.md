# iOS GWQ

安卓手机上的 iOS 运行环境。GWQ 工作室基于开源项目 iDroid 二次开发，包名 `dev.gwq.iosgwq`，签名统一为 `CN=GWQ Studio`，新版本可以直接覆盖安装。

- 官网：https://gwqdm.github.io/ios-gwq/
- 下载：见 [Releases](https://github.com/GWQdm/ios-gwq/releases/latest)
- 反馈：应用内 设置 → 支持 → 反馈（自动唤起邮箱，收件人 WE178113@qq.com）

## 这一版（3.0）

- 跟到上游 2026-12-26 的 main（`3bb2eeba`），比 2.0 多了 1000 多个文件：TV / 画中画、蜂窝、AirDrop、按键拓取、新的语言包。
- 深蓝主题：`bg #04101C`、`card #0C1B2B`、强调色 `#0A84FF`，整套调色板集中在一个 `colors.xml` 里。
- 安装向导多一行「芯片」：SoC 型号 + GPU 型号（高通平台读 `kgsl-3d0/gpu_model`），适配判断有据可查。
- 兼容模式：CPU / 内核不达标时也能强制试一次，不保证跑起来。
- 黄色的门槛警告，点「下一步」时从底部升起圆角确认条，玩家自己点「确定」才继续。
- 固件下载默认 12 条连接（可选 1/2/4/6/8/12/16），高通 Adreno 6xx 默认走 Turnip。
- 应用内检查更新：启动时自动查一次，设置 → 关于 → 检查更新 也能手动查；比对 GitHub Release 的版本号，新的就提示，点下载去拿这个仓库 release 里的 APK。
- 反馈改成邮件：写内容 → 发送 → 跳到手机上任意邮箱，正文自动带应用版本、机型、芯片、内核、内存、时间，末尾是「以下为反馈内容」。

## 编译

```sh
export ANDROID_HOME=/path/to/android-sdk   # 需要 Platform 37 与 Build-Tools 36
export ANDROID_NDK=/path/to/android-ndk
VERSION_NAME="3.0" VERSION_CODE=7 sh scripts/build-apk.sh
# 产物：build/apk/idroid.apk
```

`build/` 下的预编译件（ikernel、GPU 宿主、驱动、guest 组件）取自官方 v0.12.0 的 APK，源码树里不含这些二进制。

## 授权

上游 iDroid 为 GPL-3.0-or-later，本项目同样以 GPL-3.0-or-later 发布。
