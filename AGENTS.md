# AGENTS.md — Numerical Battle Lab

## 入口与静态文件锁
- 纯静态零依赖 1v1 自动 PK 卡牌站点，入口为本 Git 根 `index.html`（目录名旧版本号非当前版本）；产品/视觉规范见 `PRODUCT.md`、`DESIGN.md`、`README.md`。
- **静态跟踪清单硬锁**：`scripts/static-check.js` 强断言 `git ls-files` 严格等于 `EXPECTED_FILES` 且禁止旧路径；新增或删除任何跟踪文件必须同步核查 `EXPECTED_FILES` 与入口引用。保留 Pages 根目录文件（`index.html`、`.nojekyll`、`site.webmanifest`、图标与正式资源）。

## 验证命令
```bash
npm run serve        # http://127.0.0.1:8774
npm test             # node:test 全量
npm run verify       # static-check + 单测 + 产品验收 + BP 审计
npm run test:browser # Playwright 真浏览器回归（截图与报告放仓库外）
```

## 玩法、BP 评价与主题不变量
- 仅 1v1 固定卡库（96 卡 / 12 档），不引入生成器、卡编辑、技能、队伍或沙盒；稀有度用 `src/power.js` 显式倍率表不以拟合公式替换；先模拟后播放，显式/同 Seed 重播语义不变。
- BP 仅读最终属性（不读身份/等级/稀有度/当前 HP），不参与战斗或强制胜者。
- **BP 冻结池边界**：`scripts/bp-evaluation.js` 为冻结清单与 SHA-256 来源；深度审计固定 24 张 `LEGACY_CARDS`，扩卡不得改写冻结集。V2/V3 保留池已永久转为历史回归；V4 排除拟合卡对；校准/修复/保留/回归角色不可混用（保留池一旦调参即永久转回归）。保留全共同对手最终回归（Lv25/55/100 rho≥0.90、512 配对差 1pp 门槛）与负面对照预期失败，严禁删池或降门槛求绿。
- **主题约束**：12 主题注册表在 `index.html` CSS 前同步，每容器仅挂当前主题 SVG（缓存 ≤432），切换不重建业务 DOM/不重跑模拟/不取消 HP 插值；原 4 主题视觉不变，新主题单徽章 ≤110 元素 / 12 KB。
- **数据保护**：`.workbuddy/` 与外层旧扩卡 ZIP 含历史记忆/交付，未经内容与唯一性核查严禁删除；不修改测试预期。
