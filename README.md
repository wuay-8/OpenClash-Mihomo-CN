# OpenClash-Mihomo-CN

**当前版本为 V4.0 智能分流**。提供 OpenClash / Mihomo、Shadowrocket 和 Quantumult X 三份原生模板，采用标准预设。所有模板均需在本地填入自己的订阅或节点。

## V4.0 快速开始

| 客户端 | 下载模板 | 导入前的操作 |
| --- | --- | --- |
| OpenClash / Mihomo | [Clash-V4.0.yaml](./Clash-V4.0.yaml) · [Raw](https://raw.githubusercontent.com/wuay-8/OpenClash-Mihomo-CN/main/Clash-V4.0.yaml) | 替换 `proxy-providers → Airport → url`，默认每 6 小时更新节点。 |
| Shadowrocket | [Shadowrocket-V4.0.conf](./Shadowrocket-V4.0.conf) | 在 `[Proxy]` 填入自己的 Trojan 节点，启用配置并将全局路由设为「配置」。 |
| Quantumult X | [Quantumult-X-V4.0.conf](./Quantumult-X-V4.0.conf) | 在 `[server_local]` 填入自己的 Trojan 节点，启用分流模式。 |

两份 `.conf` 的七个示例节点均使用无效域名。请按地区替换地址、端口、密码和服务商要求的 TLS 参数。保留原名称或同步修改策略组中的引用，删除未使用的示例节点及对应引用。文件内的节点需要手动更新。请勿公开填入凭据后的文件。

### 默认分流

- **AI 出口**　ChatGPT / OpenAI、Claude、Gemini 等默认走「AI 固定出口」，优先使用美国同区备用。故障切换可能改变出口 IP。没有美国节点时，请为各应用改选可用地区。
- **地区优选**　Clash 模板包含 50 个策略组，按节点名称识别地区。默认测速间隔 15 分钟，可在地区组里手动指定节点。首次使用请核对地区匹配、境外 DNS 和规则下载出口。
- **应用分组**　GitHub、软件仓库、Docker、Discord、Telegram、YouTube 等可以分别调整出口。各客户端使用自身的规则格式与测速方式。

## 本地配置生成器（V3.3 / V3.2）

公开生成器仍使用旧版模板。要使用 V4.0，请直接下载上表文件。

[**V3.3 生成器**](./generator.html) · [上一版（仅远程订阅）](./generator-classic.html) · [早期双模板版](./generator-V3.3.html) · [V3.2 原版](./generator-V3.2.html)

在 GitHub 文件页点击 **Download raw file**（向下箭头），把 `generator.html` 保存到本地，用浏览器打开。单文件包含 V3.3 和 V3.2 两套模板，默认使用 V3.3。每次使用一条订阅或一份文件。

### 选择节点来源

| 方式 | 怎么操作 | 节点如何更新 |
| --- | --- | --- |
| **远程订阅** | 粘贴 Clash / Mihomo 链接，直接生成。页面只检查格式，默认设置下只替换 `Airport.url`。 | 客户端用订阅链接获取节点，默认每 6 小时更新。 |
| **下载并内置** | 在服务商处打开订阅开关，粘贴链接，点「获取节点」。确认节点数量后再生成。 | 浏览器获取一次，节点写入文件。节点变化时重新获取并生成。 |
| **导入 YAML** | 选择或拖入已下载的 Clash / Mihomo YAML，确认节点数量。可离线操作。 | 使用文件中的节点。更新时导入新文件并重新生成。 |

选好模板后，点击 **生成并下载 YAML**，把下载的文件作为本地配置[导入客户端](#导入配置)。文件名留空时，分别生成 `Clash-V3.3-local.yaml` 和 `Clash-V3.2-local.yaml`。

**订阅开关平时关闭时，建议用「下载并内置」。** 获取成功后，客户端启动时无需访问原订阅。若关闭开关也会停用节点凭据，内置后仍受服务商限制。两种内置方式都保留模板的分组、DNS 和规则，20 个规则集仍需联网下载并每日更新。

**获取失败时**，先检查开关和链接有效期。浏览器直接请求订阅地址，不携带登录 Cookie，不跟随重定向，20 秒超时。若服务商限制跨域读取（CORS）、要求登录或指定客户端，请从服务商下载或从客户端导出含节点的 Clash YAML，再切换到「导入 YAML」。

**支持的文件**为 UTF-8 编码的 YAML，最大 10 MB，最多 5,000 条。优先读取顶层 `proxies` 列表，也支持节点数组、含节点的 `payload` 或单个内置代理集合。生成器会过滤流量、到期等提示，遇到同名节点会提示修改。仅含远程订阅引用的文件、Base64 订阅和分享链接列表无法直接导入。节点以 `proxy-providers → Airport → type: inline` 写入，需使用支持该格式的 Mihomo 内核。解析使用随页面内嵌的 [js-yaml](https://github.com/nodeca/js-yaml)（MIT）。

**自定义文件名**支持中文和空格。输入 `家庭路由器` 就能下载 `家庭路由器.yaml`。已有的 `.yml` 或 `.yaml` 后缀会统一为一个 `.yaml`。切换模板时保留自定义名称，点击「恢复默认文件名」可重新使用版本默认名。

### 高级设置

| 选项 | V3.3 | V3.2 |
| --- | --- | --- |
| 默认节点 | 手动切换、自动选择或地区组 | 手动切换或地区组 |
| 境外 DNS 出口 | 可单独选择手动、自动或地区组 | 使用国内双 DoH |
| 规则下载 | 手动切换、香港、日本、新加坡或跟随「节点选择」 | 同 V3.3 |
| 订阅更新（仅远程订阅） | 6、12、24 小时或关闭 | 同 V3.3 |
| 测速间隔 | 5、10、15、30 分钟或关闭 | 默认关闭，无需设置 |

- **关闭订阅更新**会停止定时获取节点。没有可用缓存时仍会首次获取订阅。更换订阅地址后，建议在客户端手动刷新 `Airport`，以免沿用旧节点。20 个规则集仍按原计划每日更新。
- **关闭测速**会停用订阅健康检查并移除「自动选择」组，V3.3 剩余 25 个策略组。已选的自动出口改为「手动切换」，指定地区保持不变。重新开启测速后，可再次选择自动出口。
- **预览 YAML**会显示当前选项并高亮修改，可按章节跳转或点击「定位修改」。预览仅显示示例订阅地址或示例节点。两个版本分别保留本次调整，刷新页面后恢复默认。

出口设置调整的是相应策略组的初始顺序。客户端已保存的选择或插件覆写可能优先。选择地区前请确认订阅包含该地区的可用节点。

> [!WARNING]
> 仅点击「获取节点」时，浏览器才会请求你填写的地址。建议使用可信的 HTTPS 链接和文件。生成器不经第三方转换，不持久保存订阅或节点，发起下载后会清空页面中的链接和节点。**下载的 YAML 含明文订阅链接或节点凭据，请勿公开分享、截图或提交到仓库。** 请勿在文件名中填写凭据。

## 手动配置与模板下载

| 使用方式 | 配置文件 | 下载地址 |
| --- | --- | --- |
| 跟随仓库后续更新 | [Clash.yaml](./Clash.yaml) | [固定入口 Raw](https://raw.githubusercontent.com/wuay-8/OpenClash-Mihomo-CN/main/Clash.yaml) |
| 保留 V3.3 的配置 | [Clash-V3.3.yaml](./Clash-V3.3.yaml) | [V3.3 Raw](https://raw.githubusercontent.com/wuay-8/OpenClash-Mihomo-CN/main/Clash-V3.3.yaml) |

固定入口和 V4.0 文件当前内容相同。版本文件固定的是配置，引用的第三方规则集仍会更新。

> [!IMPORTANT]
> 公开 YAML 模板不含节点。请在本地将 `proxy-providers → Airport → url` 中的 `https://example.com/YOUR_SUBSCRIPTION_URL` 完整替换为自己的 Clash / Mihomo 订阅地址。
> 请勿把真实订阅、Token、UUID、密码或私钥提交到公开仓库。

## 导入配置

以下以 `Clash-V3.3-local.yaml` 为例。使用自定义名称、旧版或手动编辑的模板时，请换成实际文件名。使用远程订阅时，客户端通过 `DIRECT` 获取节点，首次启动前请确认订阅地址可以直连。内置节点的配置可直接导入。

- **OpenClash**　将本地 YAML 上传至「配置管理」，选择并启用。
- **原生 Mihomo**　在配置文件所在目录运行 `mihomo -t -f Clash-V3.3-local.yaml` 检查文件，再用 `mihomo -f Clash-V3.3-local.yaml` 启动。

首次启用后，请在面板中完成以下检查。

1. 打开「手动切换」选择可用节点，确认「规则下载」的实际选择。V4.0 和 V3.3 还需检查「境外DNS」。检查 20 个规则集是否加载成功。
2. 检查「AI 固定出口」（V3.3 为「AI服务」）「PayPal」「Telegram」的默认地区。没有对应节点时，改选「节点选择」或其他可用地区。

使用固定入口自动更新时，请通过本地覆写或转换流程填入订阅。直接更新公开模板会覆盖手工填写的地址。若当前网络无法访问 GitHub Raw，可先在能访问的设备上下载模板再导入。

### 塔台 / Stash

可将模板导入塔台，添加自己的订阅后再生成 Stash 配置。V3.3 继续使用 `classical` 和 `ipcidr` 格式的 YAML 规则集，避免转换时需要展开 MRS 文件。转换工具可能重写 DNS 或展开节点和规则。导出后请核对 DNS、地区筛选、测速、空组回退和分流顺序。若转换器无法识别带旗帜的组名或 DNS 策略，先尝试 V3.2。导出文件可能含每个节点的密码，请勿公开。

## 从 V3.2 升级到 V3.3

先备份原配置，再用新版生成器重新生成文件并导入。旧配置不会自动获得新模板，内置节点也需重新导入。要回退，可启用备份，或使用 [V3.2 模板](./Clash-V3.2.yaml) 或 [原版生成器](./generator-V3.2.html) 重新填入订阅。

| 变化 | 升级后怎么用 |
| --- | --- |
| 地区组增加旗帜 | 支持仅含旗帜和编号的节点名，也保留 `HK01`、`JP_02` 等匹配方式。组名发生变化，升级后重新检查已保存的地区选择和自定义引用。 |
| 新增「自动选择」 | 在「节点选择」中选「自动选择」，按延迟选线。默认仍是「手动切换」。 |
| 新增「境外DNS」 | 默认跟随「手动切换」。如需自动选线，请在「境外DNS」中单独选「自动选择」。 |
| 直连和境外解析分开 | 订阅获取和节点域名解析不依赖境外 DNS。境外解析使用两个 DoH 服务，不强制指定 ECS 网段。 |

### DNS 如何分流

| 查询用途 | 解析方式 |
| --- | --- |
| DNS 服务器自身的域名 | `223.5.5.5` 和 `119.29.29.29` 引导解析 |
| 代理节点域名、DIRECT 出口解析 | 阿里 DNS 与 DNSPod 的 DoH，分别由 `proxy-server-nameserver` 和 `direct-nameserver` 指定 |
| `.cn` 及 CN 规则集命中的域名 | 通过 `nameserver-policy` 使用国内双 DoH。CN 规则集加载后才参与匹配。 |
| 其余需要由内核默认解析的域名 | Cloudflare 和 Google 的 DoH（`1.1.1.1`、`8.8.8.8`），经「境外DNS」所选节点访问 |

两个境外解析服务共用同一出口。其中一个服务不可用时，另一个仍可应答。如果出口节点本身不可用，请切换「境外DNS」。已有 DoH 连接可能继续复用旧节点，必要时关闭旧连接或重启内核。配置没有设置将境外默认查询回退到国内 DNS 的策略。

Fake-IP 和代理端解析会影响实际查询次数。DNS 服务器的选择与业务流量的最终出口分别由 DNS 配置和分流规则决定。内核提示 `CN provider is Classical` 时，表示 DNS 仅使用 CN 规则集中的域名类规则，IP 分流仍由路由规则负责。

### 监听与密钥

原生模板默认关闭 `allow-lan`，混合代理端口为 `7890`，DNS 监听 `127.0.0.1:7874`，控制接口监听 `127.0.0.1:9090`。**公开模板未预设控制密钥**，请在本地配置顶层 `secret`，使用独立的随机值。

- 需要局域网设备使用代理时，调整 `allow-lan` 和 `bind-address`，通过 `lan-allowed-ips` 或防火墙限制来源。需要共享 DNS 时另行调整 `dns.listen`。
- OpenClash 可能按插件设置覆写监听地址、密钥和 DNS 参数。请核对面板密码、运行配置和防火墙，避免将控制接口暴露到公网。

## V3.3 节点和分流

远程订阅默认每 6 小时直连更新一次，内置节点不自动更新。所有模式下，规则集每 24 小时通过「规则下载」所选线路更新一次。没有已保存的选择时，「手动切换」使用过滤后的首个节点。

「自动选择」通过 `url-test` 比较访问 `https://www.gstatic.com/generate_204` 的延迟。默认健康检查间隔 10 分钟，超时 5 秒，切换容差 80 毫秒。开启懒加载，空闲时可跳过检查。**启用测速时，即使手动选线，加载或更新订阅时也可能测速并消耗流量。** 测速不会改变手动指定的节点，也不保证目标服务可用。如需关闭，请在生成器中将「测速间隔」设为「关闭」，或改用 V3.2。

地区组包括 🇭🇰 香港、🇯🇵 日本、🇺🇸 美国、🇸🇬 新加坡、🇹🇼 台湾、🇰🇷 韩国。其余节点归入「其他地区」。订阅会过滤常见的流量、到期、套餐、重置等提示条目。「手动切换」「自动选择」和地区组为空时使用 `REJECT`，请改选有节点的组。

| 策略组 | 没有已保存选择时的默认出口 |
| --- | --- |
| 节点选择、规则下载、境外DNS | 手动切换 |
| 国际流量、YouTube、国外媒体、Google、Google FCM | 节点选择 |
| AI服务、PayPal | 🇺🇸 美国 |
| Telegram | 🇸🇬 新加坡 |
| 国内流量、Microsoft、Apple、Steam、WeChat | DIRECT |
| 广告拦截 | REJECT |

- AI服务覆盖 OpenAI、Claude、Perplexity、Gemini、Google AI Studio 和 Gemini API。[上游 OpenAI 规则](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/Clash/OpenAI/OpenAI.yaml) 还包含 `stripe.com`、`sentry.io` 等共享域名。如需单独分流，可在 AI 规则之前添加例外。
- Netflix、Disney+、Max、Spotify 和 Bahamut 使用「国外媒体」，Bilibili 使用「国内流量」，TikTok 使用「国际流量」。
- DNS 使用 Fake-IP，地址池为 `198.18.0.1/16`。保留 22 条 Fake-IP 排除项。开启 HTTP、TLS、QUIC 嗅探，跳过苹果推送域名。
- 业务规则之后，先检查 CN 和已有的国内 IP，再检查 Proxy。剩余域名可在第二次匹配 CN_IP 时解析 IP，最后由「国际流量」接管。两次匹配共用一个 CN_IP 规则集。

## V3.3 常见问题

**规则集为空或更新失败怎么办？**

先确认 Airport 已加载真实节点，再检查「规则下载」所选节点能否访问 `raw.githubusercontent.com`。更换节点后手动刷新失败的规则集。若从旧版本升级，检查面板是否恢复了上次保存的地区。

**关闭 GEO 自动更新后，为什么仍有 ASN 下载日志？**

部分上游规则包含 `IP-ASN`。首次使用时若缺少 `ASN.mmdb`，内核仍可能尝试下载。请检查日志与数据库文件。

**V3.3 做过哪些验证？**

使用 Mihomo v1.19.35 检查公开模板及离线生成器下载的两个版本。在本地用模拟订阅、代理、DoH 服务和规则快照验证了冷启动、20 个规则集加载、33 个分流样例、地区与空组处理、延迟选线、DNS 出口切换和单个境外解析服务故障。另用模拟订阅验证了三种生成方式，检查两套模板在内置节点后均可从空缓存启动并加载 20 个模拟规则集。未连接真实机场，未在 OpenClash 路由器、塔台或 Stash 上实机验证。

## 历史版本

| 版本 | 主要变更 |
| --- | --- |
| [上一版生成器](./generator-classic.html) | 支持远程订阅、双模板、高级设置与自定义文件名。 |
| [V3.3](./Clash-V3.3.yaml) · [早期双模板生成器](./generator-V3.3.html) | 分流 DNS、可选自动选线、地区旗帜。早期生成器支持 V3.3 和 V3.2，仅替换订阅链接。 |
| [V3.2](./Clash-V3.2.yaml) · [离线生成器](./generator-V3.2.html) | 手动选线、空组拒绝、完整 classical 规则集、双国内 DoH |
| [V3.1.2](./Clash-V3.1.2.yaml) | 规则下载默认香港 |
| V3.1.1 | 规则地址改为 GitHub Raw，增加规则下载的地区选项 |
| [V3.1](./Clash-V3.1.yaml) | 精简地区组，调整 Telegram 选项，过滤订阅提示节点 |
| [V3](./Clash-V3.yaml) | 使用纯文字分组和 YAML 规则集，调整冷启动和 Fake-IP 配置 |
| [V2.2.1](./Clash-V2.2.1.yaml) | 修复地区误匹配和提示节点问题 |
| [V2.2](./Clash-V2.2.yaml) | 改善塔台生成 Stash 配置时的规则转换 |
| [V2.1](./Clash-V2.1.yaml) | 移除自动测速组 |
| [V2](./Clash-V2.yaml) | 引入 Provider 架构 |

## 规则来源与参考

[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Clash) · [dler-io/Rules](https://github.com/dler-io/Rules/tree/main/Clash/Provider) · [Mihomo DNS](https://wiki.metacubex.one/config/dns/) · [Mihomo 策略组](https://wiki.metacubex.one/config/proxy-groups/) · [Mihomo 路由规则](https://wiki.metacubex.one/config/rules/) · [OpenClash](https://github.com/vernesong/OpenClash)
