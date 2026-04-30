# Loon Private Rules
私有 Loon 分流规则集，用于国内主流 App 直连兜底。

## 设计目标
- 国内 App 优先直连；
- 降低 DNS / GEOIP 失败导致误走代理的概率；
- 避免小红书、微信、淘宝、美团、B 站等国内服务加载变慢；
- 规则尽量保持轻量，不替代完整 ChinaMax，只做高频 App 兜底。

## 使用方式
在 Loon 配置文件的 `[Remote Rule]` 中引用：
```ini
https://raw.githubusercontent.com/USERNAME/loon-private-rules/main/rules/ChinaAppsDirect.list, policy=🎯 直连, tag=国内App直连, enabled=true
```

如果仓库是私有仓库，需要使用 GitHub Personal Access Token 或 GitHub Raw 私有访问方案。

### 规则格式
规则文件中不写策略名，只写规则本体，例如：
```ini
DOMAIN-SUFFIX,xiaohongshu.com
DOMAIN-SUFFIX,xhscdn.com
```
策略由 Loon 的 `[Remote Rule]` 引用行中的 `policy=🎯 直连` 指定。

### 建议顺序
建议放在其他大型规则集之前：
```ini
[Remote Rule]
# 高频国内 App 直连兜底，优先级最高
https://raw.githubusercontent.com/USERNAME/loon-private-rules/main/rules/ChinaAppsDirect.list, policy=🎯 直连, tag=国内App直连, enabled=true

# 其他第三方规则
# ChinaMax / Proxy / Apple / Google 等
```

### 维护原则
* 只加入确认属于国内 App / 国内 CDN 的域名；
* 不加入容易影响国际服务的模糊域名；
* 优先使用 DOMAIN-SUFFIX；
* 少量必要场景可以使用 DOMAIN-KEYWORD；
* 暂不使用 IP-CIDR，避免维护成本过高；
* 如发现某 App 仍然走代理，优先从 Loon 日志中提取域名补充。
