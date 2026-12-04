# solana-funding-basis-monitor

Solana 永续资金费率 / 基差监测看板（只监测、不交易）

## 参赛信息

- 黑客松：Superteam Earn × CoinGecko Long Tail
- 赛道：Trading & Financial Markets
- 项目：Solana 永续资金费率 / 基差监测看板
- 本仓库是 2026 年 12 月 1 日之后新建的参赛项目，创建于 2026 年 12 月 4 日。
- 目标：12 月 12 日前出可演示版；12 月 15 日 23:59 UTC 前提交。
- 提交要求：公开 GitHub 仓库 + 不超过 3 分钟的演示视频（本阶段暂不提交、不上传演示视频）。

## 这是什么

只监测、不交易。监测 Solana 相关永续合约的资金费率与基差（永续价与现货价之差），帮助使用者看到费率与基差的变化与风险，不下单、不执行交易。

## 数据来源

- 核心数据：CoinGecko API
- Solana 链上数据是现货对照来源之一（Solana DEX 现货价作对照）。
- 每屏展示 CoinGecko 数据时，均标注：Data by CoinGecko API

## 本地运行（待补充）

1. 自备 CoinGecko API Key，放在本地 `.env` 文件中。
2. 参考 `.env.example`（不含真实密钥）。
3. 切勿把 API Key 提交到仓库。

> 注意：请勿提交任何 API Key / 密钥到本仓库。

## 状态

- [ ] 可演示版（目标：2026 年 12 月 12 日前）
- [ ] 最终提交（截止：2026 年 12 月 15 日 23:59 UTC）
