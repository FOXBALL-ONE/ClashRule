# ClashRule 仓库索引

ClashRule 提供 Clash 分流配置、sing-box 配置和可单独使用的规则列表。GitHub Actions 定期更新部分规则。

## 配置入口

| 入口 | 定位方式 |
| --- | --- |
| [ClashRule_All_in_One.yaml](ClashRule_All_in_One.yaml) | 本仓库版 Clash 分流配置。沿用 IcyBlue17 的分流策略，自有规则从 `FOXBALL-ONE/ClashRule` 的 `main` 分支获取。 |
| [IcyBlue17_All_in_One.yaml](IcyBlue17_All_in_One.yaml) | Clash 分流配置。按 `proxy-groups`、`rule-providers`、`rules` 定位策略组、规则来源和匹配顺序。覆盖 AI、媒体、游戏、Telegram、Wi-Fi Calling 等场景，兜底走 `Main`。 |
| [ACL4SSR_Online_Full.yaml](ACL4SSR_Online_Full.yaml) | ACL4SSR 风格的 Clash 分流配置。包含中文策略组、广告拦截、媒体和游戏平台分流，兜底走 `🐟 漏网之鱼`。 |
| [IcyBlue17_All_in_One_SingBox.json](IcyBlue17_All_in_One_SingBox.json) | sing-box 配置，包含 DNS、mixed/TUN 入站、出站和路由。`route.rule_set` 定义内联规则及远程 `.srs`，`route.rules` 指定路由动作或出站，兜底走 `Main`。 |
| [singbox_proxy_config](singbox_proxy_config) | 独立 Git 子模块，包含 sing-box 版本化配置和链式代理模板。子模块来源与路径见 [.gitmodules](.gitmodules)。 |

Clash 配置中，HTTP provider 的 `url` 指向实际规则来源，`path` 是客户端保存规则的路径。查分流结果时，从 `rules` 中的 `RULE-SET` 找到对应 provider，再核对其 `url` 和目标策略。

## 规则更新入口

下表的定时触发均为 UTC。五个工作流均支持手动触发，并将生成结果提交到运行分支。

| 规则 | 更新入口 | 触发与来源 |
| --- | --- | --- |
| [BaseAI.list](ruleset/BaseAI.list) | [gen_base_ai.yml](.github/workflows/gen_base_ai.yml) · [gen_base_ai.py](scripts/gen_base_ai.py) | 周三 04:00。合并 blackmatrix7 的 Anthropic、OpenAI、Gemini 和 Copilot 规则，再加入脚本中的 `EXTRA_RULES`。 |
| [geoip-cn-v4.list](ruleset/geoip-cn-v4.list) · [geoip-cn-v6.list](ruleset/geoip-cn-v6.list) | [gen_geoip_cn.yml](.github/workflows/gen_geoip_cn.yml) · [gen_geoip_cn.py](scripts/gen_geoip_cn.py) | 每天 04:00，或推送到 `main` / `master`。读取 Moedove CIRA 的国内骨干网 IPv4、IPv6 CIDR，按地址族输出。 |
| [reject.list](ruleset/reject.list) | [gen_ruleset.yml](.github/workflows/gen_ruleset.yml) · [gen_reject.py](scripts/gen_reject.py) | 推送到 `main` / `master`。合并 Quantumult X NoMalwares 和 Surge Reject No Drop，并简化生成的 Clash 规则。 |
| [telegram/AS.list](ruleset/telegram/AS.list) · [telegram/EU.list](ruleset/telegram/EU.list) · [telegram/NA.list](ruleset/telegram/NA.list) | [gen_telegram_continent_rules.yml](.github/workflows/gen_telegram_continent_rules.yml) · [generateContinentRulesByCIDR.ts](scripts/generateContinentRulesByCIDR.ts) | 手动触发。脚本读取 Telegram CIDR，调用 IPinfo 查询洲和国家，再按洲写出规则。支持 URL 和本地文件输入。 |
| [fuck-meituan.list](ruleset/fuck-meituan.list) | [fuck-meituan.yaml](.github/workflows/fuck-meituan.yaml) | 每天 12:00。工作流内联 Bash，使用 `dig` 查询目标域名的 A 和 AAAA 记录，再写成 IPv4 `/32` 和 IPv6 `/128` 规则。 |

三个 Python 生成器在 CI 中使用 Python 3.11，读取网络来源后写入 `ruleset/`。Telegram 工作流使用 Bun 和 [bun.lock](bun.lock)，要求设置 `IPINFO_TOKEN` secret，可通过 `IPINFO_BASE_URL` 仓库变量覆盖 API 地址。TypeScript 的 Node 类型声明由 [package.json](package.json) 和 [tsconfig.json](tsconfig.json) 配置。

IcyBlue17 Clash YAML 的 provider URL 指向 `BaseAI.list` 和 `fuck-meituan.list`。`geoip-cn-v4.list`、`geoip-cn-v6.list`、`reject.list` 及三个 Telegram 洲规则可从 `ruleset/` 单独获取。

## 其他规则

| 用途 | 文件 |
| --- | --- |
| Apple 中继与 Wi-Fi Calling 定位 | [apple-intelligence.list](ruleset/apple-intelligence.list) · [apple-wificall-locate.list](ruleset/apple-wificall-locate.list) |
| 海外云服务 IP 段和腾讯云域名 | [aliyun.list](ruleset/aliyun.list) · [tencent.list](ruleset/tencent.list) · [tencentcloud.list](ruleset/tencentcloud.list) |
| 游戏与下载 | [biligames.list](ruleset/biligames.list) · [fuck-gryphline.list](ruleset/fuck-gryphline.list) · [game-dl-cdn.list](ruleset/game-dl-cdn.list) · [hypixel.list](ruleset/hypixel.list) · [steam-community.list](ruleset/steam-community.list) |
| 媒体与网盘 | [emby.list](ruleset/emby.list) · [pikpak.list](ruleset/pikpak.list) |
| PCDN 与其他域名集合 | [pcdn.list](ruleset/pcdn.list) · [trash.list](ruleset/trash.list) |

## 常见修改入口

- 调整 AI 分流时，查 IcyBlue17 Clash YAML 的 `BaseAI` provider 和策略组。增补合并规则时改生成器的 `EXTRA_RULES`。sing-box 使用自己的内联匹配和远程规则集。
- 排查 Telegram 分流时，按客户端查规则来源。IcyBlue17 Clash YAML 的 `TGDC1`、`TGDC24`、`TGDC5` 指向远程 US、NL、SG 规则。sing-box 使用 `TelegramUS`、`TelegramNL`、`TelegramSG`。ACL4SSR 的 `DC1`、`DC24`、`DC5` URL 指向 `ruleset/Telegram/dc*.list`，这些路径在当前 Git 文件清单里缺失。
- 调整 Clash 链式代理时，查 [dialer-proxy.js](scripts/dialer-proxy.js) 的 `main(config)`。它补充 `shengang`、`huri` 订阅和对应策略组，再按节点名称写入 `dialer-proxy`。脚本内有待替换的订阅链接。
- 仓库忽略规则见 [.gitignore](.gitignore)。
