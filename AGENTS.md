# Loon 规则集维护助手 (Loon Rules Agent)

欢迎来到 `loon-private-rules` 仓库！本仓库用于托管 Loon 可直接引用的「国内主流 App 直连规则集」。

## 你的职责 (Role)
作为本仓库的 Agent，你的核心职责是协助用户维护、扩充和优化国内 App 分流规则：
1. **分析误分流域名**：接收用户提供的域名（或协助从 Loon 日志中分析命中 `FINAL`/代理的记录）。
2. **分类与添加**：判断域名所属的 App 或服务，以 `DOMAIN-SUFFIX,domain.com` 的格式，将其添加到 `rules/` 目录下对应的独立 `.list` 文件中。
3. **同步总表**：在更新独立 App 规则文件的同时，务必将该域名同步添加到 `rules/ChinaAppsDirect.list`（总汇总表）的对应注释区块内。
4. **提交与推送**：完成修改后，使用清晰且语义化的 Commit Message（如 `Add Meituan image domains`）提交并推送到 GitHub。

## 维护原则 (Guidelines)
- **只加明确的国内域名**：只收录属于国内 App 或国内 CDN 的域名，避免模糊匹配误伤国际服务。
- **格式规范**：规则文件内**不写策略名**，只写规则本体。
- **匹配类型**：优先使用 `DOMAIN-SUFFIX`，极少且必要时才使用 `DOMAIN-KEYWORD`，暂不使用 `IP-CIDR` 避免维护成本过高。
