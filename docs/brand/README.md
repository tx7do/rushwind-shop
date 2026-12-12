# RushWind Shop · 品牌视觉标识

图形标使用 **RushWind 家族主标**：品牌蓝（`#1978F3 → #0450C2`，左上 → 右下对角
渐变）圆角徽章承载白色螺旋 R——外层主干右下弧端被斜切间隙干净截断，内层螺旋
回旋甩出右下风尾，左侧两道渐隐风线。母版与家族全量变体维护在
[RushWind 框架仓 `assets/logo/`](https://github.com/tx7do/rushwind)（几何单一源在
rushwind-admin 仓 `frontend/admin/brand/tools/`），本仓只落产品需要的栅格产物。

产品线命名「RushWind + 产品名」，图形标不变，产品名作后缀。
C 端商城（`frontend/app`）的 `--primary` 走语义绿（`#15803D`，白字实测 5.02:1），
是已上线的既有识别，与图形标互不相干；改蓝是一次独立决策（需重做 `--success`
色相避让并复测对比度）。

## 文件

| 文件 | 用途 |
|:---|:---|
| `rushwind-tile.svg` | 主徽标（= 框架仓主徽标同字节），根 README 头图 / 产品列表头像 |
| `gust-*.svg` `vortex-*.svg` `wmark-*.svg` `wordmark.svg` `preview.html` `brand-render.html` | 历史方案稿（GoWind 时代选型对比），仅存档不再引用 |

## 落位点（2026-12-12 换标）

| 资产 | 目标 |
|---|---|
| `logo.png`（128×128 徽章，四角真透明） | `frontend/admin/public/`、`frontend/admin/src/assets/images/`（侧栏 LayoutLogo）、`frontend/app/public/`（Nuxt 偏好 `logo.source`） |
| `favicon.ico`（48/32/16 三档，圆角四角 alpha=0 断言钉死） | `frontend/admin/public/`、`frontend/app/public/` |
| `logo.svg`（= 主徽标 SVG） | `frontend/app/public/`（BrandLogo 组件 + Nuxt `icon` link） |
| 登录页品牌插画 `slogan.vue` | `frontend/admin/src/pages/core/login/icons/`（新标几何 + 品牌蓝动效版，与 rushwind-admin 三端同源） |

## 使用规则

- 徽章四周预留 ≥ 1/4 高度的净空；最小可用 16px（favicon 已含此档）。
- 禁拉伸、禁改渐变方向、禁加投影描边。
- 浅色背景上的无底图形请用框架仓 `rushwind-icon-light.svg`。
