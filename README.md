<p align="center"><img src="media/flowat.png" width="128" alt="浮了的红色浮标图标"></p>
<h1 align="center">浮了 · FlowAt</h1>
<p align="center">给 Mac 的流量监测工具。看实时网速，也能回头查出是哪款应用用掉了流量。</p>
<p align="center"><b>4.5 · Build 54</b>　 ·　macOS 13+　 ·　Apple 芯片</p>
<p align="center"><a href="https://github.com/zjyart/FlowAt/releases/download/v4.5.0/FlowAt-4.5-Build54-arm64.dmg"><strong>下载 DMG</strong></a>　 ·　<a href="https://github.com/zjyart/FlowAt/releases/download/v4.5.0/FlowAt-4.5-Build54-arm64.zip">下载 ZIP</a>　 ·　<a href="https://github.com/zjyart/FlowAt/releases">更新记录</a>　 ·　<a href="PRIVACY.md">隐私说明</a></p>

![概览中同时显示实时上传与下载曲线、累计用量柱图、来源应用和流量路径](media/home.png)

## 下午三点，谁用掉了这么多流量？

点一下「累计用量」中三点那根柱子，直接进入这一小时的流量分析。你能看到每款应用上传了多少、下载了多少，还能看出它走的是直连、代理还是隧道。未能判断的连接会单独标为「未确认」。

![按时间查看流量，左下方的流带连接了网络路径与具体应用](media/analysis.png)

把鼠标移到应用名上，左侧流带会突出显示这款应用的路径，分时曲线同时过渡到它的用量。点一下路径可以锁定，再点一次解锁。

![选中微信后，流带和分时曲线同步显示微信的网络用量](media/focus.png)

*以上为演示数据。*

## 日常使用

- **菜单栏**　关掉主窗口仍能看网速。可以切换小窗里的指标，并设置开机登录时自动启动。
- **移动与热点**　连接热点时单独记录用量，还可以设置当天额度。
- **VPN 与代理**　查看隧道和代理入口的使用情况。无需安装代理软件即可查看常规流量。
- **历史查询**　按日期和时间回看已经采集的记录，支持导出 CSV。应用排行仅覆盖实际监测的时间，可能与开机以来的网卡累计不同。

## 安装

1. 选择上方 DMG 或 ZIP。已安装旧版 Traffic 的用户，请先退出旧版，保留原来的历史数据。
2. 打开磁盘映像或解压，将 FlowAt 拖入「应用程序」文件夹。
3. 打开一次即可进入主窗口，菜单栏小工具会一同加载。首次使用会显示欢迎页，可以在这里关闭默认开启的使用统计。

这个版本需要 Apple 芯片和 macOS 13 或更新的系统。安装包只做了本地签名，未经 Apple 公证，macOS 可能阻止打开。下载后可对照 [SHA-256 校验值](SHA256-4.5-Build54.txt) 核实文件。请遵守设备的安全策略。

## 数据与反馈

应用流量记录保存在本机。使用统计会发送随机安装编号、版本和构建号，服务器记录活跃日期。可随时在「监测设置」中关闭。详见[隐私说明](PRIVACY.md)。

[反馈问题](https://github.com/zjyart/FlowAt/issues/new)时，请注明系统与应用版本、操作步骤和实际结果。请隐去网络地址、应用列表等私人信息。

此仓库仅用于发布闭源版本和使用说明。第三方资源的许可见[使用条款](LICENSE.md)。
