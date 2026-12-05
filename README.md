# v2rayN-Smart-Routing-Rule-Set

个人自用 v2rayN 全方位智能分流配置方案，涵盖底层数据库更新、广告拦截、AI 与海外核心服务代理、国内服务及局域网直连。

---

## 第一步：配置基础更新源（必须先做）

打开 v2rayN 主界面，点击顶部菜单栏 **「设置」 -> 「参数设置」 -> 「v2rayN 设置」**，将底部的三个来源地址按以下内容填写（注意保留 `{0}` 占位符，**不要带方括号或多余符号**）：

1. **Geo 文件来源 (可选)**（用于 Xray 核心更新 `geoip.dat` 和 `geosite.dat`）：
   ```text
   [https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/](https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/){0}
   ```
2. **sing-box ruleset 文件来源 (可选)**（用于 sing-box 核心 / Tun 模式更新 `.srs` 规则）：
   ```text
   [https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/sing/geo/](https://raw.githubusercontent.com/MetaCubeX/meta-rules-dat/sing/geo/){0}
   ```
3. **路由规则集来源 (可选)**（用于获取官方路由模板）：
   ```text
   [https://raw.githubusercontent.com/2dust/v2rayCustomRoutingList/master/](https://raw.githubusercontent.com/2dust/v2rayCustomRoutingList/master/){0}
   ```

> **保存与更新：** 填好后点击右下角 **「确定」** 保存，然后回到主界面点击顶部 **「检查更新」 -> 「更新 Geo 文件」**，等待底部日志提示更新成功后再进行下一步。

---

## 第二步：导入本仓库路由规则集

### 1. 本规则集订阅地址 (Raw URL)
```text
[https://raw.githubusercontent.com/AIX-Open/v2rayN-Smart-Routing-Rule-Set/main/v2rayn_rules.json](https://raw.githubusercontent.com/AIX-Open/v2rayN-Smart-Routing-Rule-Set/main/v2rayn_rules.json)
```

### 2. 导入与启用步骤
1. 打开 v2rayN 主界面，点击顶部 **「设置」 -> 「路由设置」 -> 「添加」**。
2. **别名**：填写自定义名称（例如：`全方位智能分流`）。
3. **域名解析策略**：选择 `IPIfNonMatch`；**sing-box 域名解析策略**：选择 `prefer_ipv4`。
4. **可选地址 (Url)**：粘贴上方的 **本规则集订阅地址**。
5. 点击窗口左上角的 **「从订阅 Url 中导入规则」**，确认列表加载出 9 条规则后，点击右下角 **「确定」** 保存。
6. 回到 v2rayN 主界面，在底部状态栏的 **「路由」** 下拉菜单中，切换选中刚创建的 `全方位智能分流` 即可生效。

---

## 第三步：内置分流规则策略说明

规则按**从上到下**的顺序依次匹配，具体逻辑如下：

| 顺序 | 规则名称 | 动作 (`outboundTag`) | 匹配内容 | 作用说明 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | 阻断 QUIC | `block` | `udp:443` | 屏蔽 HTTP/3 协议，防止 YouTube 等网页视频卡顿或绕过分流 |
| **2** | 广告拦截 | `block` | `geosite:category-ads-all` | 屏蔽常见网页、App 内置广告及追踪器 |
| **3** | 局域网与私有地址直连 | `direct` | `geosite:private`, `geoip:private` | 确保路由器后台、NAS、局域网设备访问不走代理 |
| **4** | 常见下载协议直连 | `direct` | `protocol: bittorrent` | 防止 BT/PT 下载流量消耗代理节点流量 |
| **5** | AI 与海外核心服务代理 | `proxy` | `openai`, `anthropic`, `google`, `github`, `telegram` | 强制 ChatGPT、Claude、Google 等走代理，防止误判直连 |
| **6** | 苹果与微软国内服务直连 | `direct` | `geosite:apple-cn`, `geosite:microsoft@cn` | 让 iCloud、App Store、Windows 更新走国内高速直连 |
| **7** | 国内常见域名直连 | `direct` | `geosite:cn` | 淘宝、微信、抖音、国内网银等全部直连 |
| **8** | 国内 IP 与公共 DNS 直连 | `direct` | `geoip:cn`, `223.5.5.5`, `119.29.29.29` | 兜底匹配所有国内服务器 IP 及阿里/腾讯公共 DNS 走直连 |
| **9** | 兜底代理（白名单） | `proxy` | `port: 0-65535` | 凡未命中上述规则的其余海外流量，全部自动走代理 |
