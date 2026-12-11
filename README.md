# Shadowrocket routing / Shadowrocket 分流配置

**EN.** Routing configuration only. Import your own proxy node separately. PROXY follows the selected node; FINAL uses PROXY. This repository contains no node credentials.
**ZH.** 本仓库只提供分流配置。代理节点需要单独导入；PROXY 使用当前选中的节点，默认策略为 PROXY。仓库不包含节点凭据。

## Import / 导入

https://raw.githubusercontent.com/StrivingLee/shadowrocket-rules/main/personal-vps-staged.conf

**EN.** Add this raw HTTPS URL under Shadowrocket Config, download and select Use Config, then set Global Routing to Config. Keep a working connection while downloading. The app retains a local copy; refresh it after repository updates.
**ZH.** 在 Shadowrocket 的配置页添加此原始 HTTPS 地址，下载后选择使用配置，并将全局路由设为配置模式。下载时保持网络可用。应用会保存本地副本，仓库更新后需要刷新。

## Policy / 分流策略

**EN.** Gemini web (`gemini.google.com`), the Antigravity site (`antigravity.google`), `antigravity-unleash.goog`, and the three exact Antigravity API rules use the `Antigravity-API` group, which selects the separately imported node named `美国USLA-A`. The group requires that node name in Shadowrocket. The remaining Google rules and the Apple and iCloud exceptions use `PROXY`. Configured mainland domains and China IPs use `DIRECT` when no earlier rule matches.
**ZH.** Gemini 网页（`gemini.google.com`）、Antigravity 网站（`antigravity.google`）、`antigravity-unleash.goog` 和三条 Antigravity API 域名规则使用 `Antigravity-API` 策略组，选中单独导入的 `美国USLA-A` 节点。小火箭中的节点名称须与配置一致。其余 Google 规则以及 Apple 和 iCloud 的例外规则使用 `PROXY`。配置中的国内域名及中国 IP 在未命中更早规则时使用 `DIRECT`。

## Credits / 致谢

**EN.** The full Google and Antigravity rule list comes from @ai_fengshou on X. The source rules retain their types and precede the generic .cn and China IP DIRECT rules. [Original post](https://x.com/ai_fengshou/status/2126327317299712024) · [Rules reply](https://x.com/ai_fengshou/status/2126327321166852584)

**ZH.** 完整的 Google 与 Antigravity 规则清单来自 X 上的 @ai_fengshou。本配置沿用原帖的规则类型，并将整段放在通用 .cn 和中国 IP 直连规则之前。 [原帖](https://x.com/ai_fengshou/status/2126327317299712024) · [规则回复](https://x.com/ai_fengshou/status/2126327321166852584)
