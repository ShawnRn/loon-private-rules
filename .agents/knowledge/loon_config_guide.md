# 仓库结构与 Loon 配置指南 (Repository & Loon Config Guide)

本文档旨在帮助后续接手的 Agent 快速理解本仓库的文件结构、业务逻辑以及它们在 Loon 客户端中的实际作用。

## 1. 核心目录结构与文件用途

本仓库是一个标准的 Loon 远程规则集（Remote Rule）托管仓库，主要目录与文件如下：

- **`rules/`**：存放所有的核心规则文件（后缀为 `.list`）。
  - **`ChinaAppsDirect.list`**：**最重要的核心总表**。它包含了所有国内 App 和通用 CDN 的直连规则合集。大多数普通用户在 Loon 中只引用这一个文件即可满足日常直连兜底需求。**注意：任何对子文件的修改，都必须同步反映到此总表中。**
  - **`XiaoHongShu.list`, `WeChat.list`, `BiliBili.list` 等**：按具体业务/大厂拆分的独立规则文件。存在意义是方便高阶用户只对特定 App 进行分流控制。
  - **`CDNDirect.list`**：国内常见 CDN 和云服务的公共直连库，避免将图片、视频缓存等大流量误引到代理节点。

- **`loon/`**：存放配置与示例。
  - **`remote-rule-example.conf`**：配置示例文件，向用户展示如何在自己的 Loon `[Remote Rule]` 块中正确引入本仓库的链接，以及推荐的摆放位置。

- **`AGENTS.md` & `.agents/`**：AI 工作域配置（Vibe-Coding）。包含技能定义（skills）与工作流（workflow），指导 AI 如何标准化地迭代规则集。

## 2. 规则文件 Raw URL 参考

仓库地址：`https://github.com/ShawnRn/loon-private-rules`

以下是每个规则文件对应的 GitHub Raw URL（可直接用于 Loon `[Remote Rule]` 引用）：

| 文件 | 说明 | Raw URL |
|------|------|---------|
| `ChinaAppsDirect.list` | 核心总表（推荐引用） | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/ChinaAppsDirect.list` |
| `XiaoHongShu.list` | 小红书 / RED | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/XiaoHongShu.list` |
| `WeChat.list` | 微信 / 腾讯 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/WeChat.list` |
| `BiliBili.list` | 哔哩哔哩 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/BiliBili.list` |
| `ByteDance.list` | 抖音 / 字节跳动 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/ByteDance.list` |
| `Ali.list` | 阿里 / 淘宝 / 支付宝 / 高德 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/Ali.list` |
| `JD.list` | 京东 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/JD.list` |
| `Meituan.list` | 美团 / 大众点评 / 猫眼 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/Meituan.list` |
| `CDNDirect.list` | 国内通用 CDN / 云服务 | `https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/CDNDirect.list` |

### Loon `[Remote Rule]` 引用配置

只引用总表（推荐大多数用户）：
```ini
[Remote Rule]
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/ChinaAppsDirect.list, policy=🎯 直连, tag=国内App直连, enabled=true
```

按 App 单独引用（高阶用法）：
```ini
[Remote Rule]
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/XiaoHongShu.list, policy=🎯 直连, tag=小红书, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/WeChat.list, policy=🎯 直连, tag=微信, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/BiliBili.list, policy=🎯 直连, tag=B站, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/ByteDance.list, policy=🎯 直连, tag=字节跳动, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/Ali.list, policy=🎯 直连, tag=阿里系, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/JD.list, policy=🎯 直连, tag=京东, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/Meituan.list, policy=🎯 直连, tag=美团, enabled=true
https://raw.githubusercontent.com/ShawnRn/loon-private-rules/main/rules/CDNDirect.list, policy=🎯 直连, tag=国内CDN, enabled=true
```

> **注意**：本仓库为 Public 仓库，上述 Raw URL 可被 Loon 直接拉取，无需 Token。

## 3. 规则文件语法与设计哲学

在 Loon 中，远程规则集可以自带策略，也可以不带策略。**本仓库采用了「纯域名集」的无状态设计**：

- **无策略（Policy-Free）**：
  - ✅ 正确的库内格式：`DOMAIN-SUFFIX,example.com`
  - ❌ 错误的库内格式：`DOMAIN-SUFFIX,example.com,🎯 直连`
  - **原因**：规则本身的意图是“框定这批域名属于谁”，而“这批域名走直连还是走代理”的选择权应该交给用户的 Loon 主配置（在引用时通过 `policy=...` 声明）。

- **匹配类型优先级**：
  1. **`DOMAIN-SUFFIX` (域名后缀匹配)**：**首选**。匹配该域名的所有子域名。例如 `DOMAIN-SUFFIX,taobao.com` 可完美覆盖 `s.taobao.com` 等子域。
  2. **`DOMAIN-KEYWORD` (关键字匹配)**：**极少使用**。只有在特征极其明显、绝对不会误伤国际域名时才使用（如 `xhscdn`）。否则极易导致误直连。
  3. **`IP-CIDR` / `IP-CIDR6`**：**原则上不使用**。国内 CDN 的 IP 调度极其复杂且动态变化，静态 IP 规则维护成本极高，超出轻量兜底的设计初衷。

## 4. 本仓库解决的痛点与协同原理

理解本仓库存在的意义，有助于你在排查问题时做出更准确的决策。

### 为什么需要这个规则集？
Loon 用户通常会在主配置末尾使用 `GEOIP,CN,🎯 直连` 和 `FINAL,🐟 漏网之鱼`。
当 DNS 解析偶发性超时或被污染，或者某些国内 App 的新域名没有被及时收录进 `GEOIP` 数据库时，Loon 会将其判定为 `FINAL`，从而将这些国内大流量数据错误地导入到代理节点，导致“加载慢”、“图片刷不出”、“耗费代理流量”。

### 协同原理 (执行链)
1. **最高优兜底**：本规则集被建议放在 Loon `[Remote Rule]` 的最前面。
2. **拦截**：当小红书发出 `xhscdn.com` 请求时，即便 DNS 还未返回 IP，Loon 也能凭借 `DOMAIN-SUFFIX` 规则立刻拦截请求。
3. **强制直连**：由于用户引用时指定了 `policy=🎯 直连`，该请求将绕过后续所有的 IP 验证和 `FINAL` 漏斗，直接发起本地连接，从而实现秒开。

## 5. Agent 日常维护建议

当用户提出需求时，请基于以上原理进行判断：
- 拿到报错域名后，先辨别它是否真的是纯国内服务。
- 如果确定是国内服务，严格遵守无策略规则格式，将域名添加进对应的业务 `.list` 文件，**并追加**到 `ChinaAppsDirect.list` 中。
- 时刻保持目录整洁，提交日志描述清晰。
