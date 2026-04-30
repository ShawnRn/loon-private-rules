# Skill: 添加新域名到直连规则 (Add New Domain)

当你需要向直连规则中添加新域名时，请严格遵循以下步骤：

1. **归类目标**：
   - 确认该域名属于哪个 App（例如：`xhscdn.com` 属于小红书，对应 `XiaoHongShu.list`）。
   - 如果是通用国内云服务/CDN，归入 `CDNDirect.list`。
   - 如果是新 App 且现有文件不匹配，可以新建一个独立的 `.list` 文件。

2. **修改独立文件**：
   - 打开对应的 `rules/xxx.list`。
   - 在文件末尾追加新域名，格式通常为 `DOMAIN-SUFFIX,example.com`。

3. **同步修改汇总文件**（重要）：
   - 打开 `rules/ChinaAppsDirect.list`。
   - 找到对应的 App 注释分类区域（例如 `# 微信 / 腾讯`）。
   - 将相同的规则追加到该区域内，保持分类整洁。

4. **语法检查**：
   - 确保没有逗号后面的多余空格。
   - 确保没有写入 `policy=...` 等策略后缀。

5. **提交并推送**：
   - 运行 Git 提交：`git commit -am "Add [App/服务名称] direct domains"`
   - 推送代码：`git push`
