# 220 战斗 APK 侧对接（PR-220）

## 文件

| 路径 | 内容 |
|---|---|
| `tools/battle_replies.lua` | 战斗三件套应答参考实现（PrepareBattleReq/ChallengeStageReq/ChallengeStageRsp，Bootstrap 风格） |
| `docs/battle-apk-integration.md` | **接入说明**：接入点、最小 diff、字段算法（07 设计对齐）、状态合同、实测种子、验收对照 |

## 性质

reference-only：不动运行时 Lua/资源/打包；字段事实来自 PR-1 实机验证 + 第三团队 07 设计 + 新协作者抓包（1503 失败分支）。
