# Shadowrocket routing / Shadowrocket 分流配置

**EN.** Routing configuration only. Import your own proxy node separately. PROXY follows the selected node; FINAL uses PROXY. This repository contains no node credentials.
**ZH.** 本仓库只提供分流配置。代理节点需要单独导入；PROXY 使用当前选中的节点，默认策略为 PROXY。仓库不包含节点凭据。

## Import / 导入

https://raw.githubusercontent.com/StrivingLee/shadowrocket-rules/main/personal-vps-staged.conf

**EN.** Add this raw HTTPS URL under Shadowrocket Config, download and select Use Config, then set Global Routing to Config. Keep a working connection while downloading. The app retains a local copy; refresh it after repository updates.
**ZH.** 在 Shadowrocket 的配置页添加此原始 HTTPS 地址，下载后选择使用配置，并将全局路由设为配置模式。下载时保持网络可用。应用会保存本地副本，仓库更新后需要刷新。

## Policy / 分流策略

**EN.** 622 rules, including 345 DIRECT entries. Apple/iCloud and the specific Google .cn suffixes use PROXY; configured mainland domains and China IPs use DIRECT unless an earlier rule matches. Review the file before use; coverage depends on rule order and network conditions.
**ZH.** 共 622 条规则，其中 345 条 DIRECT。Apple/iCloud 和指定的 Google .cn 后缀使用代理；配置中的国内域名及中国 IP 使用直连，较早匹配的规则优先。使用前请检查规则，实际覆盖取决于规则顺序与网络条件。

## Credits / 致谢

**EN.** Thanks to @ai_fengshou on X for pointing out the Google .cn routing priority issue. This configuration adapts the three suffix exceptions ahead of the generic .cn DIRECT rule. [Original post](https://x.com/ai_fengshou/status/2126327317299712024) · [Rules reply](https://x.com/ai_fengshou/status/2126327321166852584)

**ZH.** 感谢 X 上的 @ai_fengshou 提醒 Google .cn 域名的规则优先级问题。本配置将其中三条后缀例外放在通用 .cn 直连规则之前。 [原帖](https://x.com/ai_fengshou/status/2126327317299712024) · [规则回复](https://x.com/ai_fengshou/status/2126327321166852584)
