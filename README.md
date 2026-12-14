# 📺 TVBox 配置合集

[![stars](https://img.shields.io/github/stars/Inliang/tvbox?style=flat-square&label=stars&labelColor=555&color=blue&logo=github&logoColor=white)](https://github.com/Inliang/tvbox/stargazers) [![forks](https://img.shields.io/github/forks/Inliang/tvbox?style=flat-square&label=forks&labelColor=555&color=blue&logo=git&logoColor=white)](https://github.com/Inliang/tvbox/network/members) [![issues](https://img.shields.io/badge/issues-0%20open-green?style=flat-square&labelColor=555&logo=github&logoColor=white)](https://github.com/Inliang/tvbox/issues) [![watchers](https://img.shields.io/github/watchers/Inliang/tvbox?style=flat-square&label=watchers&labelColor=555&color=blue&logo=github&logoColor=white)](https://github.com/Inliang/tvbox/watchers)
[![contributors](https://img.shields.io/github/contributors/Inliang/tvbox?style=flat-square&label=contributors&labelColor=555&color=blue&logo=github&logoColor=white)](https://github.com/Inliang/tvbox/graphs/contributors) [![license](https://img.shields.io/github/license/Inliang/tvbox?style=flat-square&label=license&labelColor=555&color=blue&logo=gnu&logoColor=white)](https://github.com/Inliang/tvbox/blob/main/LICENSE) [![views](https://img.shields.io/badge/views-1908253-blue?style=flat-square&labelColor=555&logo=googleanalytics&logoColor=white)](https://github.com/Inliang/tvbox)

给 TVBox / OK 影视 / 影视仓用的配置文件。**只提供配置地址和直播列表，不提供影片，也不提供播放功能。**

## 三步开始

**1. 装一个播放器** —— 电视/盒子装「电视版」，手机/平板装「手机版」，见下方[下载客户端](#下载客户端)。

**2. 填入配置地址** —— 复制下面主配置的网址，在 App 里「设置 → 配置地址 → 粘贴 → 重启」：

| 版本 | 站点数 | 直播分组 | 配置地址 |
| --- | ---: | ---: | --- |
| **主配置（推荐，日常用这个）** | 126 | 10 | https://raw.githubusercontent.com/Inliang/tvbox/main/zijian.json |
| 扩展配置（站点多，首次加载慢） | 509 | 10 | https://raw.githubusercontent.com/Inliang/tvbox/main/zijian-full.json |

**3. 打开直播** —— 首页进入「直播」，默认就是「流畅优选」分组，可直接看。

不想复制网址？[网页版接口库](https://inliang.github.io/tvbox/)可搜索、一键复制（48 个配置 / 585 个站点）；也可本地直接打开 `docs/index.html`。

## 直播怎么看

主配置内置 10 个直播分组，默认第一组「流畅优选·测速」：

| 分组 | 内容 |
| --- | --- |
| **流畅优选·测速** | 约 1378 个频道 / 1669 条线路，快线路排在最前 |
| 全部频道·聚合 | 约 1378 个频道 / 3169 条线路，每频道最多 6 条线路 |
| 其他分组 | Kimentanm、develop202、vbskycn、iptv-org·中国/港澳台、bestfan、全网聚合·高清、港澳台·精选、4K超清精选 |

- **切换线路**：同一频道的备用源收在「线路 1/N」里，卡了就切下一条；「（备用）」不会单独显示成一个节目。
- **自动更新**：直播列表每 6 小时自动同步并重新测速，快线路排在前面。上表频道/线路数是某次同步的快照，会小幅变化；测速是采集时的网络快照，换宽带或地区后结果也会变。
- **找港台频道**：在「港澳台频道」分组，或用「港澳台·精选」。中国香港、中国澳门、中国台湾地区频道都在这里。
- **关于 4K**：公网真 4K 很少，标 4K 的频道码率可能偏低，以实际播放为准。

## 下载客户端

电视盒子/智能电视装「电视版」，手机/平板装「手机版」；近几年设备基本都是 64 位，老盒子或安装报错再换 32 位。OK 影视直链始终指向官方最新版。

| 客户端 | 设备 | 64 位 | 32 位 |
| --- | --- | --- | --- |
| **OK 影视 / 影视仓**（推荐） | 电视版 | [下载 · 55 MB](https://github.com/FongMi/Release/releases/latest/download/leanback-arm64_v8a.apk) | [下载 · 47 MB](https://github.com/FongMi/Release/releases/latest/download/leanback-armeabi_v7a.apk) |
| **OK 影视 / 影视仓**（推荐） | 手机/平板 | [下载 · 55 MB](https://github.com/FongMi/Release/releases/latest/download/mobile-arm64_v8a.apk) | [下载 · 47 MB](https://github.com/FongMi/Release/releases/latest/download/mobile-armeabi_v7a.apk) |
| q215613905（Java） | 通用 | [下载 · 19 MB](https://github.com/j4Uq/TVBoxOSC/releases/download/20260914-1520/TVBox_q215613905_20260914-1520-java64.apk) | [下载 · 18 MB](https://github.com/j4Uq/TVBoxOSC/releases/download/20260914-1520/TVBox_q215613905_20260914-1520-java32.apk) |
| q215613905（Python） | 通用 | [下载 · 31 MB](https://github.com/j4Uq/TVBoxOSC/releases/download/20260914-1520/TVBox_q215613905_20260914-1520-python64.apk) | [下载 · 30 MB](https://github.com/j4Uq/TVBoxOSC/releases/download/20260914-1520/TVBox_q215613905_20260914-1520-python32.apk) |
| MBox（竖屏） | 手机/平板 | [下载 · 40 MB](https://github.com/XiaoRanLiu3119/TVBoxOS-Mobile/releases/download/v1.1.1/MBox_v1.1.1_release_20240828.apk)（通用） | 同左 |
| takagen99 | 通用 | [下载 · 7 MB](https://github.com/takagen99/Box/releases/download/v1.0.0-alpha/app-release.apk)（旧版通用） | 同左 |

更多客户端：[TVBox](https://tvbox.clbug.com/) · [q215613905/TVBoxOS](https://github.com/q215613905/TVBoxOS) · [takagen99/Box](https://github.com/takagen99/Box) · [猫影视复刻](https://github.com/mingjieyemen/CatVodOpen) · [皮皮虾](https://t.me/pipixiawerun)。

别人的配置也可导入：[饭太硬](http://www.饭太硬.top/tv/) · [okjack](https://jihulab.com/okcaptain/kko/raw/main/ok.txt) · [王二小](http://tvbox.王二小放牛娃.xyz) · [摸鱼儿](http://我不是.摸鱼儿.top) · [南风](https://agit.ai/Yoursmile7/TVBox/raw/branch/master/XC.json) · [电视](https://raw.githubusercontent.com/qist/tvbox/master/jsm.json) · [俊于](http://home.jundie.top:81/top98.json) · [橘子柚](https://raw.githubusercontent.com/hackyjso/box/main/jzy.txt)。备用接口：[潇洒](https://raw.githubusercontent.com/qist/tvbox/master/xiaosa/api.json) · [饭太硬](https://raw.githubusercontent.com/qist/tvbox/master/fty.json)。

国内网络若打不开 GitHub，用代理替换网址里的 `github.com` / `raw.githubusercontent.com`（择一）：`https://github.moeyy.xyz`、`https://mirror.ghproxy.com/`、`https://gh-proxy.com`、`https://ghproxy.net`。

## 常见问题

- **获取配置失败**：确认网址从 `https://` 完整复制、能访问 `raw.githubusercontent.com`；国内网络用上面的代理。
- **更新后还是旧内容**：GitHub / CDN 有缓存，等 5～10 分钟。
- **直播卡顿**：优先用「流畅优选·测速」；仍卡就切下一条线路。测速是采集时的网络快照，不代表你家宽带。
- **明文 http 流点不开**：Android 9+ 默认禁明文，换 OK 影视 / FongMi 系客户端。
- **看不到节目预告**：部分频道上游没有节目单，属正常。
- **想去掉风景慢直播**：在客户端跳过该分组即可。

开发者维护说明见 [DEVELOPMENT.md](DEVELOPMENT.md)。

## 免责声明

本站仅收集、整理并测试公开 TVBox 配置地址，不提供、不存储、不分发任何音视频内容，也不提供播放功能。内容由第三方提供，仅供学习与技术交流。配置模板借鉴 [饭肥猫](http://肥猫.com) 等公开接口，在此致谢。如权利人认为索引地址侵犯权益，请通过 Issue 联系删除。

---

## ⭐ Star 历史

<p align="center">
  <a href="https://star-history.com/#Inliang/tvbox&Timeline"><img src="https://api.star-history.com/svg?repos=Inliang/tvbox&type=Timeline" alt="Star History" width="720"></a>
</p>
