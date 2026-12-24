# [⬇ 下载《界隙》1.1 参赛版 APK](https://github.com/ZeyKG/JieXi-Download/releases/download/v1.1/VRPico-Android-Shipping-arm64.apk)

**PICO Space Program · 沉浸式内容创作赛道**　｜　PICO 头显 · ARM64 · 715 MB · 免登录

点击上方标题即可下载。安装这一个 APK 即可游玩，无需另下资源包。评审请使用顶部的 **1.1** 原包。

[查看 1.1 原始发布记录](https://github.com/ZeyKG/JieXi-Download/releases/tag/v1.1)　·　[下载 SHA-256 校验文件](https://github.com/ZeyKG/JieXi-Download/releases/download/v1.1/SHA256SUMS.txt)

原包于北京时间 2026 年 12 月 19 日 05:31:59 在 GitHub 公开。此页链接指向当时发布的同一文件。

`SHA-256  4d51fda657bc9d8a21684898e3497e3c1575c99611fd9372f31ae447af7ad183`

## 1.1 更新内容

在左腕设置中可切换「流畅」「推荐」「清晰」三档。初次启动使用推荐画质，战斗时由系统根据负载调整场景分辨率。判定圈和文字使用独立图层。

三关 BOSS 战放宽出拳方向判定，降低护盾遮挡，调整场景渲染并更新中文字体。五首曲目与十份参赛谱面保持不变。

1.1 发行包已在 PICO 官方模拟器由 1.0 覆盖升级，验证了冷启动、片头和「顺时针旋转黑洞」提示。PICO Space Pro 的目标为 72 FPS，实际帧率和清晰度待真机验证。

## 安装与启动

1. 准备支持空间透视、手势追踪和 OpenXR 的 PICO 头显，系统需支持 Android API 32 或更高版本。推荐使用 PICO 4 Ultra。PICO Space Pro 真机尚未验证。
2. 通过 USB 连接头显，在头显上按需开启开发者模式和 USB 调试，并向当前电脑授权。使用 PICO 开发者工具安装下载的 APK。已安装 Android 平台工具的用户也可在下载目录运行下面的命令。
3. 在头显应用库中查找「界隙」，必要时切换至「未知来源」。完成房间设置、启用手势追踪，按设备提示确认所需空间和手部权限。内置曲目无需游戏账号或外部文件。

```sh
adb install -r VRPico-Android-Shipping-arm64.apk
adb shell am start -n com.betweenworlds.jiexi/com.epicgames.unreal.GameActivity
```

若已安装相同签名的旧版，可用 `adb install -r VRPico-Android-Shipping-arm64.apk` 覆盖。出现签名冲突时，请使用没有同名测试版的头显。卸载旧版可能丢失本地存档和谱面。

## 首次体验

- 在空旷、安全的区域站立。开场短片可向左挥手跳过。伸手朝向中央黑洞并顺时针旋转，再顺时针转动「倒悬之城」入口，选择「普通模式」开始。
- 原地向虚拟墙面挥拳，无需触碰真实墙壁。外圈与内圈重合时朝目标出拳，双拳拍连续挥出左右两拳，防守拍同时举起双臂格挡。
- 抬起左腕可打开设置、暂停或返回现实。也可体验「天体回廊」和「自由选曲」，或从「拳套印记」更换元素。

## 1.1 版本校验

- 包名为 `com.betweenworlds.jiexi`，版本为 1.1（11），UE 5.8 · ARM64 · ASTC · Shipping。
- 文件大小为 714,775,985 字节。SHA-256 为 `4d51fda657bc9d8a21684898e3497e3c1575c99611fd9372f31ae447af7ad183`。
- Windows PowerShell 校验命令为 `Get-FileHash -Algorithm SHA256 .\VRPico-Android-Shipping-arm64.apk`。

## 下载与模拟器排查

若下载中断，请用浏览器继续下载，或在已有部分文件的目录里用 Windows PowerShell 续传。完成后按上面的 SHA-256 核对文件。

```powershell
curl.exe -fL -C - -o VRPico-Android-Shipping-arm64.apk https://github.com/ZeyKG/JieXi-Download/releases/download/v1.1/VRPico-Android-Shipping-arm64.apk
```

**仅适用于 Windows 版 PICO 6.3.1 模拟器。** 若启动后退回桌面，先重新打开游戏。本次测试中，模拟器偶发 `!hasKHRSwapchainExtension` 图形初始化错误。在独立模拟器里临时将 Android 界面渲染器设为 `skiagl`，启动游戏后恢复原设置，已进入「顺时针旋转黑洞」界面。

下面的 PowerShell 命令仅用于遇到该错误、且原值为 `skiavk` 的模拟器。先用 `adb devices` 确认模拟器编号。不要对头显真机运行。

```powershell
$emu = 'emulator-5554'
if ($emu -notmatch '^emulator-[0-9]+$') { throw '请确认模拟器编号' }
$before = adb -s $emu shell getprop debug.hwui.renderer
if ($before -ne 'skiavk') { throw '原设置不同，请保留原设置' }
try {
    adb -s $emu shell setprop debug.hwui.renderer skiagl
    adb -s $emu shell am start -W -n com.betweenworlds.jiexi/com.epicgames.unreal.GameActivity
    Start-Sleep -Seconds 16
} finally {
    adb -s $emu shell setprop debug.hwui.renderer $before
}
```

---

[1.0 历史版本](https://github.com/ZeyKG/JieXi-Download/releases/tag/v1.0)　·　[1.0 APK](https://github.com/ZeyKG/JieXi-Download/releases/download/v1.0/VRPico-Android-Shipping-arm64.apk)　·　[校验文件](https://github.com/ZeyKG/JieXi-Download/releases/download/v1.0/SHA256SUMS.txt)　已安装 1.1 的设备可能限制降级，请保留存档。
