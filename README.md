# AI 个人档案 · 老赵（脱敏公开版）

> 换 AI / 换电脑：连上 GitHub → 按序读本仓库 → 立即恢复协作上下文。
> 本仓库为**脱敏版**：只保留规则、框架、口径边界；精确数字、证件、家庭细节不入库，需要时查飞书「01 工作·电梯制造 → 记忆总档」或个人底稿。

## 恢复步骤（新 AI 必读）
1. `README.md` — 恢复入口与修改规则
2. `IDENTITY.md` — 我是谁
3. `RULES.md` — 我的规矩（最高优先级）
4. `CONTEXT.md` — 项目背景
5. `CHANGELOG.md` — 最近改了什么

## 文件职责
| 文件 | 内容 | 维护人 |
|---|---|---|
| README.md | 恢复入口、修改规则 | 小助 |
| IDENTITY.md | 身份、协作约束 | 小助 |
| RULES.md | 风格、禁忌、数据纪律、工作流 | 小助 |
| CONTEXT.md | 餐饮 / 制造 / 转型框架 | 小助 |
| CHANGELOG.md | 变更流水 | 小助 |

## 修改规则（强制）
- **每次改动必须 commit**，message 格式：`profile: <改了什么> | <原因> | YYYY-MM-DD`
- **同步更新 CHANGELOG.md**：日期、改动、原因。
- 公开仓库**不写**：证件号、精确住址、手机号、银行卡号、未脱敏的经营数字、第三方姓名。
- 敏感业务数字只写口径与边界，具体值查飞书；拿不准标"待核验"，不臆断。
- 一次性指令不升为永久；用户纠正后提炼精简规则并合并去重。

## 连接信息
- 仓库：`laozhao-cd/ai-profile`（public，脱敏）
- **读取**：WorkBuddy GitHub 连接器 / 网页，随时可读
- **写入**：连接器无写权限（403）。需老赵提供 fine-grained PAT（仅授权本仓库、Contents=Read and write），走 REST `PUT /repos/{owner}/{repo}/contents/{path}` 写入；PAT 一次性使用，不落盘、不写进文件
- 本机 git 走 `github.com` 被网络拦截，`api.github.com` 可达——写入只走 API

---
建档：2026-12-02 · 脱敏公开：2026-12-02
