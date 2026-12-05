<div align="center">
    <h1>my Debug Video<sup>TV</sup></h1>


![GitHub Repo stars](https://img.shields.io/github/stars/mytv-android/myDV)
![GitHub all releases](https://img.shields.io/github/downloads/mytv-android/myDV/total)
[![Android Sdk Require](https://img.shields.io/badge/Android-6.0%2B-informational?logo=android)](https://apilevels.com/#:~:text=Jetpack%20Compose%20requires%20a%20minSdk%20of%2023%20or%20higher)
[![GitHub](https://img.shields.io/github/license/mytv-android/myDV)](https://github.com/mytv-android/myDV)

</div>
<div  align="center">
    <img src="./img/banner.png" alt="myDV" width="100%"/>
    <p>卡是正常的，保持深呼吸</p>
</div>

## 宣传视频

<p align="center">
  <a href="https://youtu.be/yeTvMUA5-0k">
    <img src="https://i.ytimg.com/vi/yeTvMUA5-0k/maxresdefault.jpg" alt="myDV 2.4 宣传视频" width="640" style="border-radius: 16px;">
  </a>
</p>

## 界面

以下截图来自 Android 模拟器实拍，同一版本 `2.3.45`，覆盖手机、平板、电视、折叠屏与双面屏五种形态。

<table>
  <tr>
    <td align="center"><img src="screenshots/phone.png" height="430" alt="myDV 手机"/><br/><sub>手机 · 1080×2400</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%"><img src="screenshots/fold.png" width="430" alt="myDV 折叠屏"/><br/><sub>折叠屏 · 2208×1840</sub></td>
    <td align="center" width="50%"><img src="screenshots/dualscreen.png" width="520" alt="myDV 双面屏"/><br/><sub>双面屏 · 2784×1800</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/tablet.png" width="380" alt="myDV 平板"/><br/><sub>平板 · 2560×1600</sub></td>
    <td align="center"><img src="screenshots/tv.png" width="430" alt="myDV 电视"/><br/><sub>电视 · 1920×1080</sub></td>
  </tr>
</table>

## 使用教程

### 下载

通过右侧release进行下载

- **配套插件**：如果需要在电脑端一键推送 Cookie 到电视，可在仓库下载配套浏览器插件 [myDV-cookie-pusher-v1.0.zip](./myDV-cookie-pusher-v1.0.zip)（解压后在 Chrome / Edge 扩展管理中以开发者模式加载扩展即可）。

### 安装

可以使用我们的姊妹项目[mytv-android](https://github.com/mytv-android/mytv-android)来安装（但你需要先安装它）

另外推荐使用[易用TV助手](https://github.com/pangtugg/easytv-partner)来管理和查看有关配置教程

### Cookie填写

- 如需登录，需要在设置中填写Cookie，这需要在网页端中获取。你需要登录网页端（https://www.douyin.com ），并使用Chrome插件（例如https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm ），并从插件复制登录后的所有Cookie（就举例的插件而言，点击插件，点击右下角的Export，选择以“Header String”格式导出，图文并茂教程可以参考这里的第一步和第二步https://support-orig.hubstudio.cn/7794/e1fd ）.
- 不要在控制台使用``document.cookie``来获取，因为一些敏感Cookie不能被此方式获取到.
- 如果以上信息未能帮助到你，你还可以参考https://github.com/mytv-android/myDV/issues/25

### 操作方式

~~按到哪儿算哪儿吧~~

- 上下左右键移动焦点
- 返回键打开导航栏
- 在视频页使用左键/点击屏幕左部分显示视频推荐面板，右键/点击屏幕右部分显示进度条，继续点击左键或右键快进/快退视频
- 使用确认键/点击中间部分屏幕以暂停/播放视频
- 支持手势向左向右拖拽以快退/快进
- 连续按两次退出以退出应用

### 卸载

请在安装后24小时内卸载，因为这个项目不是用来在TV上刷视频的，只是告诉你AI写的代码有多厉害。


## 信息获取

可以来这个群里玩，虽然它是隔壁项目的群（懒得建新的了）

<div align="center">
    <img src="./img/QRCode.png" width="48%"/>
</div>

## Star History

<a href="https://www.star-history.com/?repos=mytv-android%2Fmydv&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=mytv-android/mydv&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=mytv-android/mydv&type=date&legend=bottom-right" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=mytv-android/mydv&type=date&legend=bottom-right" />
 </picture>
</a>

## 著作权、许可证声明和致谢

- AI写的代码，也不知道它都抄了谁的代码，在此一并感谢了！
