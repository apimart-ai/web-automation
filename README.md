# web-automation

Claude Code 插件 —— **浏览器 UI 自动化构建 skill**。

驱动网站/控制台的真实页面做批量账号操作（登录、注册、充值、取 token、抓 UI），
**照着页面点，不逆向接口**。按任务在 **Playwright / DrissionPage / 浏览器 MCP** 之间选工具，
并套用一套健壮批量风格：先摸页面出地图再写码、等信号不死等、逐项隔离、结果留痕+去重+续跑、
支付类「钱不可逆」（DRY_RUN / 支付前查重 / 超时绝不重点）。

## 安装

在 Claude Code 里执行：

```
/plugin marketplace add apimart-ai/web-automation
/plugin install web-automation@apimart-web-automation
```

装好后，说"帮我自动化某个站 / 批量充值 / 抓这个页面"即会触发该 skill。

## 更新

```
/plugin marketplace update apimart-web-automation
```

## 内容

- `web-automation/skills/web-automation/SKILL.md` —— 主指南（选工具 + 通用铁律 + 过风控/OTP + 钱不可逆）
- `web-automation/skills/web-automation/references/playwright.md` —— Playwright 骨架
- `web-automation/skills/web-automation/references/drissionpage.md` —— DrissionPage 骨架
