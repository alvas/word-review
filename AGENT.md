# Agent 使用说明（查词复习）

LLM agent 操作本 app 时优先用程序接口，不要靠截图猜：

- 页面加载后 `window.AppAgent` 可用（version 1）：
  - `AppAgent.stats()` → `{total, due, page}`
  - `AppAgent.listWords({limit})` → `[{en, zh, tags, stage, due, reviews, weak}]`
  - `AppAgent.due()` → 今日到期词 `[{en, zh, due}]`
  - `AppAgent.lookup("word")` → 切到查询页并查词（异步，结果稍后读）
  - `AppAgent.result()` → 最近结果 `{input, translation, dir}` 或 null
  - `AppAgent.showPage("review"|"lookup"|"history"|"settings")`
- 键盘：Alt+1–4 切 tab，tab 栏左右方向键；所有按钮有文字或 aria-label。
- 数据在浏览器 localStorage + 私有 GitHub repo 同步；接口永不返回令牌/key。
- 设计/逻辑准则见 DESIGN_RULES.md（唯一正本在本 repo）。
