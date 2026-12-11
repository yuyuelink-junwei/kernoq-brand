# Kernoq 核诺科技 · 矢量标识文件

字标已全部转为路径（SVG 里没有任何 `<text>`），换机器、换浏览器、印刷放大都不会变形。

## 文件说明

| 文件 | 用途 |
|---|---|
| `kernoq-mark.svg` | 纯图形标，透明底，任意背景 |
| `kernoq-mark-tile.svg` | 图形标 + 深色底板，社交头像、App 图标 |
| `kernoq-mark-mono-white.svg` | 纯白单色图形标，单色印刷、极暗背景 |
| `kernoq-logo-horizontal-dark.svg` | 横排，深底用（页头、导航、邮件签名） |
| `kernoq-logo-horizontal-light.svg` | 横排，浅底用（文档、白底页面） |
| `kernoq-logo-horizontal-mono-white.svg` | 横排纯白，单色印刷 |
| `kernoq-logo-stacked-dark.svg` | 上下排，深底（名片、方形版位、社交头图） |
| `kernoq-logo-stacked-light.svg` | 上下排，浅底 |
| `icons/` | 16 / 32 / 48 / 180 / 512 位图，给 favicon 和 App 图标 |

## 品牌色

| 名称 | HEX | 用途 |
|---|---|---|
| 主色 深邃科技蓝 | `#08101E` | 背景 |
| 核心蓝 | `#0055FF` | 主干、主强调 |
| 高亮青 | `#00E5FF` | 核心点、渐变端 |
| 辅助白 | `#FFFFFF` | 深底文字 |
| 灰阶 | `#B0C4DE` | 次级文字、分隔线 |

浅底版本文字用 `#0B1424`（比主色略提亮，避免发灰）。

## 字体

- 英文：**Inter**（SemiBold 640）
- 中文：**Noto Sans SC / 思源黑体**（Medium 500）

两者均为 SIL Open Font License，可商用。字标已转曲，日常使用不需要安装字体；重新排版时才需要。

## 用法

```html
<!-- 网站页头 -->
<img src="/assets/kernoq-logo-horizontal-dark.svg" alt="Kernoq 核诺科技" height="40">

<!-- favicon -->
<link rel="icon" type="image/png" sizes="32x32" href="/icons/favicon-32.png">
<link rel="apple-touch-icon" sizes="180x180" href="/icons/apple-touch-icon-180.png">
```

## 使用规则

- 图标最小 16px，低于这个尺寸只用 `kernoq-mark.svg`
- 图形标四周留白不小于图形高度的 1/4
- 不要拉伸、不要改渐变方向、不要在彩色图形标后面加深色以外的底色
- 单色场景直接用 mono 版，不要自己调灰度

## 重新生成

改完 `make_logo.py` 里的字号、间距、颜色后运行：

```bash
python3 make_logo.py
```

依赖：`pip install fonttools cairosvg`，字体放在 `fonts/`（Inter.ttf、NotoSansSC.ttf 可变字体）。
