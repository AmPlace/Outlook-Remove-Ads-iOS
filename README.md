# Outlook 去广告（Loon / Surge / Quantumult X / Shadowrocket / Stash / Egern）

纯分流规则拦截 iOS 版 Microsoft Outlook 原生广告及广告归因域名，**无需开启 MITM**，低功耗且不影响正常邮件收发与账号同步。

## 目录结构

```text
Outlook-Remove-Ads-iOS/
├── Loon/
│   └── Outlook_Remove_Ads.lpx          # Loon 插件
├── Surge/
│   └── Outlook_Remove_Ads.sgmodule     # Surge / Shadowrocket 模块
├── QuantumultX/
│   └── Outlook_Remove_Ads.list         # Quantumult X 远程分流
├── Stash/
│   └── Outlook_Remove_Ads.stoverride   # Stash 覆写
├── Egern/
│   └── Outlook_Remove_Ads.yaml         # Egern 模块
├── LICENSE
└── README.md
```

## 功能特性

- **纯规则分流、免 MITM**：Outlook 广告走独立域名，无需解密 HTTPS 或配置根证书。
- **一条后缀覆盖全节点**：`DOMAIN-SUFFIX,adnxs.com,REJECT` 覆盖 `msft-ssp.adnxs.com`、`msft-ssp-apac.adnxs.com`、`acdn.adnxs.com`、`mediation.adnxs.com` 及各地区 `*-ib.adnxs.com` 节点。
- **拦截广告 SDK 与归因追踪**：同时拦截 `adsdk.bing.net`、`skan.singular.net` 及兜底广告域名 `mobileads.microsoft.com`、`outlookads.live.com`。
- **零误伤**：保留正常邮件收发、OAuth 登录与账号配置同步。

## 安装方式

### Loon

- **一键导入**：[点击导入到 Loon](loon://import?plugin=https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Loon/Outlook_Remove_Ads.lpx)
- **插件链接**：
  ```text
  https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Loon/Outlook_Remove_Ads.lpx
  ```

### Surge / Shadowrocket

在 **Surge 模块（Modules）** -> **安装新模块**，或 **Shadowrocket 模块** 中填入：

```text
https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Surge/Outlook_Remove_Ads.sgmodule
```

### Quantumult X

在 `[filter_remote]` 中添加（策略设为 `reject`）：

```text
https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/QuantumultX/Outlook_Remove_Ads.list, tag=Outlook 去广告, force-policy=reject, update-interval=86400, opt-parser=false, enabled=true
```

### Stash

- **一键导入**：[点击导入到 Stash](https://link.stash.ws/install-override/raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Stash/Outlook_Remove_Ads.stoverride)
- **覆写链接**：
  ```text
  https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Stash/Outlook_Remove_Ads.stoverride
  ```

### Egern

在 **模块（Modules）** 中导入：

```text
https://raw.githubusercontent.com/AmPlace/Outlook-Remove-Ads-iOS/main/Egern/Outlook_Remove_Ads.yaml
```

## 使用说明

1. 本规则**不需要开启 MITM**，导入启用即可生效。
2. 启用后请**彻底划掉 Outlook 后台并重新打开**（清掉本地已缓存的旧广告）。
3. 如发现新的广告域名，欢迎提 Issue 或 PR（**提交前请务必脱敏，不要上传包含 Cookie / Token / 邮箱信息的原始 `.har` 文件**）。

## 规则说明

### 已拦截域名

| 规则 | 作用 |
| --- | --- |
| `DOMAIN-SUFFIX,adnxs.com` | Xandr / AppNexus SSP 原生广告下发、曝光打点及各地区节点 |
| `DOMAIN,adsdk.bing.net` | Microsoft / Bing 广告 SDK 与创意资源 |
| `DOMAIN,mobileads.microsoft.com` | Microsoft 移动端广告域名（兜底） |
| `DOMAIN,outlookads.live.com` | Outlook 广告域名（兜底） |
| `DOMAIN,skan.singular.net` | Singular 广告归因追踪 SDK |

### 刻意保留的域名（不拦截）

| 域名 | 作用 |
| --- | --- |
| `outlook.office.com` / `outlook.office365.com` | 正常邮件收发与自动发现接口 |
| `substrate.office.com` | 联系人、头像与个人资料 |
| `roaming.officeapps.live.com` | 漫游设置与账号同步 |

## 免责声明

- 本项目仅用于个人网络调试与学习交流，请勿用于任何商业或违反相关服务条款的用途。
- 使用本插件产生的一切后果由使用者自行承担。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
