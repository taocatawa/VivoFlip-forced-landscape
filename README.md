# VivoFlip 强制横屏

一个通过 Shizuku 调整屏幕方向的 Android 工具，适合需要手动切换横屏方向的场景。APK 安装后的应用名为「一键横屏」。

## 当前版本 1.3.1

- 发布页：[v1.3.1](https://github.com/taocatawa/VivoFlip-forced-landscape/releases/tag/v1.3.1)
- 安装包：[yijian-hengping-v1.3.1.apk](https://github.com/taocatawa/VivoFlip-forced-landscape/releases/download/v1.3.1/yijian-hengping-v1.3.1.apk)（仓库里的 [`base.apk`](./base.apk) 是同一份）
- 源码工程：[yijian-hengping-android-studio-v1.3.1.zip](https://github.com/taocatawa/VivoFlip-forced-landscape/releases/download/v1.3.1/yijian-hengping-android-studio-v1.3.1.zip)

1.3.1 重排了玻璃界面：主操作只留「一键横屏」，开关和已选应用分组显示，移除应用需要再确认一次。旋转逻辑与 1.2.10 相同：横屏 90°、反向横屏 270°、竖屏 180°、倒置 0°。需要 Android 12 或更高，且只支持 arm64。这是 debug 签名包；如果手机上已安装旧的正式签名版本，需要先卸载再安装。1.2.10 仍保留在仓库里，体积更小，最低支持 Android 8.0，但没有新界面。

## 下载与安装

1. 从[发布页](https://github.com/taocatawa/VivoFlip-forced-landscape/releases/tag/v1.3.1)下载 `yijian-hengping-v1.3.1.apk`，在手机上打开并安装。若系统提示禁止安装，请按提示允许当前下载或文件管理应用安装未知来源应用。
2. 安装并启动 [Shizuku](https://shizuku.rikka.app/zh-hans/)。可以使用无线调试或 Root 启动；无线调试需先开启开发者选项和无线调试。
3. 打开「一键横屏」，按提示连接 Shizuku，并在弹出的授权请求中允许该应用访问 Shizuku。

## 使用方法

1. 在应用中选择要操作的显示屏及方向。选择「一键横屏」切换为横屏，也可以选择「反向横屏」「竖屏」「倒置」或「跟随传感器」。
2. 查看应用内回读状态，确认系统是否接受了方向设置。
3. 如果游戏或其他应用把方向改回去，可以开启「持续按住」：应用会约每 2.5 秒重新设置一次方向，可能需要持续运行前台服务。
4. 如需快速操作，下拉手机快捷设置，进入开关编辑界面，把「一键横屏」磁贴添加到快捷开关。磁贴会操作上次选中的显示屏。

## 注意事项

- 1.3.0 最低支持 Android 12，且只含 arm64。能否正常切换取决于手机系统、显示屏及 Shizuku 的运行状态。不同机型和系统版本的实际效果尚未验证。
- 重启手机后，如使用无线调试启动 Shizuku，通常需要重新启动 Shizuku 并确认授权状态。
- 若横屏没有生效，请先检查 Shizuku 是否正在运行、应用是否已获授权，以及是否选对显示屏；部分应用可能会自行修改方向。
- 仓库提供的是 APK 和使用说明，APK 内部显示名称仍为「一键横屏」。
