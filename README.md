# OpenClash-Mihomo-CN

面向中国大陆网络环境的 OpenClash / Mihomo 配置模板。**当前版本为 V3.2**，使用手动选节点、Fake-IP DNS 和 20 个远程 YAML 规则集。

## 本地配置生成器

[**下载单文件生成器 generator.html**](./generator.html) · 内置 V3.2 模板，下载后可离线使用，无需安装或启动服务器。

1. 点击上方链接，在 GitHub 文件页右上角点击 **Download raw file**（向下箭头）。请确认保存的文件名为 `generator.html`。
2. 用浏览器打开下载的 HTML，粘贴一条完整的 Clash / Mihomo 订阅链接，点击 **生成并下载 YAML**。如果浏览器限制读取剪贴板，可在输入框中直接按 `⌘V`、`Ctrl+V` 或长按粘贴。
3. 将生成的 `Clash-V3.2-local.yaml` 作为本地配置导入客户端。具体步骤见下方「导入配置」。

生成器仅在本地替换 `proxy-providers → Airport → url`，其余设置保持不变。链接默认隐藏，预览只展示公开模板。发起下载后，输入框会清空。页面不上传或持久化保存链接，也不会请求订阅进行验证。客户端启用配置后才需要联网获取节点和规则。

> [!WARNING]
> **下载的 YAML 含有明文订阅凭据，请勿公开分享、截图或提交到仓库。** 可以分享未修改的 `generator.html`。本地 HTML 不会自动更新，升级模板时请重新下载对应版本的生成器。

## 手动配置与模板下载

| 使用方式 | 配置文件 | 下载地址 |
| --- | --- | --- |
| 跟随仓库后续更新 | [Clash.yaml](./Clash.yaml) | [固定入口 Raw](https://raw.githubusercontent.com/wuay-8/OpenClash-Mihomo-CN/main/Clash.yaml) |
| 保留 V3.2 的配置 | [Clash-V3.2.yaml](./Clash-V3.2.yaml) | [V3.2 Raw](https://raw.githubusercontent.com/wuay-8/OpenClash-Mihomo-CN/main/Clash-V3.2.yaml) |

两个文件当前内容相同。版本文件固定的是配置，引用的第三方规则集仍会更新。

> [!IMPORTANT]
> 公开模板不含节点。请在本地将 `proxy-providers → Airport → url` 中的 `https://example.com/YOUR_SUBSCRIPTION_URL` 完整替换为自己的 Clash / Mihomo 订阅地址。
> 请勿把真实订阅、Token、UUID、密码或私钥提交到公开仓库。

## 导入配置

使用生成器时，直接导入 `Clash-V3.2-local.yaml` 即可。手动编辑模板的用户请换用自己保存的文件名。订阅通过 `DIRECT` 获取，首次启动前请确认订阅地址可以直连。

- **OpenClash**　将本地 YAML 上传至「配置管理」，选择并启用。
- **原生 Mihomo**　在配置文件所在目录运行 `mihomo -t -f Clash-V3.2-local.yaml` 检查文件，再用 `mihomo -f Clash-V3.2-local.yaml` 启动。

首次启用后，请在面板中完成以下检查。

1. 打开「手动切换」选择可用节点，确认「规则下载」的实际选择。检查 20 个规则集是否加载成功。
2. 检查「AI服务」「PayPal」「Telegram」的默认地区。没有对应节点时，改选「节点选择」或其他可用地区。

使用固定入口自动更新时，请通过本地覆写或转换流程填入订阅。直接更新公开模板会覆盖手工填写的地址。若当前网络无法访问 GitHub Raw，可先在能访问的设备上下载模板再导入。

### 塔台 / Stash

可将模板导入塔台，添加自己的订阅后再生成 Stash 配置。V3.2 继续使用 `classical` 和 `ipcidr` 格式的 YAML 规则集，避免转换时需要展开 MRS 文件。请检查生成结果中的节点、地区筛选和规则集，并确认客户端支持 `empty-fallback` 及 `RULE-SET` 的 `no-resolve` 参数。

## 从 V3.1.2 升级

先备份正在使用的本地配置。旧版地址会继续提供原版本，需要升级时请选择上方的 V3.2 文件或固定入口。回退时可直接启用本地备份，或下载下方对应的历史版本后重新填写订阅。

| 变更 | 升级后需要注意 |
| --- | --- |
| 规则下载 | 首次默认跟随「手动切换」，使用过滤后的首个节点。习惯香港线路可手动选「香港」。已保存的选择可能优先恢复。 |
| 地区筛选 | 支持 `HK01`、`JP_02`、`US03`、`SG01` 等命名，同步更新「其他地区」。 |
| 空组处理 | 「手动切换」和地区组为空时使用 `empty-fallback: REJECT`，避免意外直连。节点存在但超时仍需手动切换。 |
| 规则覆盖 | China、Apple、Netflix、Proxy 改用完整的 `_Classical.yaml`，分别使用新缓存路径。首次升级需重新下载这四份文件。 |
| DNS 与分流 | 业务规则优先匹配域名和已有 IP，减少提前解析。补充 Google AI Studio 和 Gemini API 的精确域名规则。 |
| 监听范围 | 原生 Mihomo 默认仅本机访问代理、DNS 和控制接口。共享给局域网设备前请看下方说明。 |

### 监听与密钥

原生模板默认关闭 `allow-lan`，混合代理端口为 `7890`，DNS 监听 `127.0.0.1:7874`，控制接口监听 `127.0.0.1:9090`。**公开模板未预设控制密钥**，请在本地配置顶层 `secret`，使用独立的随机值。

- 需要局域网设备使用代理时，调整 `allow-lan` 和 `bind-address`，通过 `lan-allowed-ips` 或防火墙限制来源。需要共享 DNS 时另行调整 `dns.listen`。
- OpenClash 可能按插件设置覆写监听地址、密钥和 DNS 参数。请核对面板密码、运行配置和防火墙，避免将控制接口暴露到公网。

## 节点和分流

机场订阅每 6 小时更新一次，规则集每 24 小时更新一次。所有策略组均为手动选择，不启用定时测速。节点超时时需手动换线。

地区组包括香港、日本、美国、新加坡、台湾、韩国。其余节点归入「其他地区」。订阅会过滤常见的流量、到期、套餐、重置等提示条目。

| 策略组 | 没有已保存选择时的默认出口 |
| --- | --- |
| 节点选择、规则下载 | 手动切换 |
| 国际流量、YouTube、国外媒体、Google、Google FCM | 节点选择 |
| AI服务、PayPal | 美国 |
| Telegram | 新加坡 |
| 国内流量、Microsoft、Apple、Steam、WeChat | DIRECT |
| 广告拦截 | REJECT |

- AI服务覆盖 OpenAI、Claude、Perplexity、Gemini、Google AI Studio 和 Gemini API。[上游 OpenAI 规则](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/OpenAI/OpenAI.yaml) 还包含 `stripe.com`、`sentry.io` 等共享域名。如需单独分流，可在 AI 规则之前添加例外。
- Netflix、Disney+、Max、Spotify 和 Bahamut 使用「国外媒体」，Bilibili 使用「国内流量」，TikTok 使用「国际流量」。
- DNS 使用 Fake-IP，地址池为 `198.18.0.1/16`。阿里 DNS 和 DNSPod 提供 DoH 解析。开启 HTTP、TLS、QUIC 嗅探，跳过苹果推送域名。
- 业务规则之后，先检查 CN 和已有的国内 IP，再检查 Proxy。剩余域名可在第二次匹配 CN_IP 时解析 IP，最后由「国际流量」接管。两次匹配共用一个 CN_IP 规则集。

## 常见问题

**规则集为空或更新失败怎么办？**

先确认 Airport 已加载真实节点，再检查「规则下载」所选节点能否访问 `raw.githubusercontent.com`。更换节点后手动刷新失败的规则集。若从旧版本升级，检查面板是否恢复了上次保存的地区。

**关闭 GEO 自动更新后，为什么仍有 ASN 下载日志？**

部分上游规则包含 `IP-ASN`。首次使用时若缺少 `ASN.mmdb`，内核仍可能尝试下载。请检查日志与数据库文件。

**V3.2 做过哪些验证？**

使用 Mihomo v1.19.35 检查两个 YAML 文件，在本地模拟环境中验证了 20 个规则集加载、3 种空缓存启动场景和 33 个域名或 IP 分流样例。测试使用模拟订阅和本地数据库，未连接真实机场，也未在 OpenClash 路由器、塔台或 Stash 上实机验证。

## 历史版本

| 版本 | 主要变更 |
| --- | --- |
| [V3.1.2](./Clash-V3.1.2.yaml) | 规则下载默认香港 |
| V3.1.1 | 规则地址改为 GitHub Raw，增加规则下载的地区选项 |
| [V3.1](./Clash-V3.1.yaml) | 精简地区组，调整 Telegram 选项，过滤订阅提示节点 |
| [V3](./Clash-V3.yaml) | 使用纯文字分组和 YAML 规则集，调整冷启动和 Fake-IP 配置 |
| [V2.2.1](./Clash-V2.2.1.yaml) | 修复地区误匹配和提示节点问题 |
| [V2.2](./Clash-V2.2.yaml) | 改善塔台生成 Stash 配置时的规则转换 |
| [V2.1](./Clash-V2.1.yaml) | 移除自动测速组 |
| [V2](./Clash-V2.yaml) | 引入 Provider 架构 |

## 规则来源与参考

[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash) · [dler-io/Rules](https://github.com/dler-io/Rules/tree/main/Clash/Provider) · [Mihomo 策略组](https://wiki.metacubex.one/config/proxy-groups/) · [Mihomo 路由规则](https://wiki.metacubex.one/config/rules/) · [OpenClash](https://github.com/vernesong/OpenClash)
