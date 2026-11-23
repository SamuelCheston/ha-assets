<div align="center">
  <h1>ha-assets</h1>
  <p><strong>从排队到结算，共用一套视觉语言。</strong></p>
  <p><a href="./README.md">English</a></p>
</div>

ha-assets 为 MatchCoreArena-Client 与 SamuelClient 提供 SVG 视觉词汇。设计师和开发者可以共用一套图标、状态、流程、段位、纹理与品牌图形。

## 为什么选择 ha-assets

- **规模与秩序并存。** 104 个 SVG 对应 48 个稳定 ID，引用无需猜测文件名。
- **适配界面尺寸。** 图标、流程和玩法图形提供尺寸变体，适用于不同展示场景。
- **为主题而生。** `currentColor` 与 `--ha-*` 变量让图形接入宿主色彩和状态。
- **浏览即可验收。** 浏览器接触表按组展示整套素材，便于视觉检查。

## 进一步了解

- [素材目录与稳定 ID](manifest.json) — 机器可读清单
- [浏览器接触表](preview.html) — 分组视觉预览
- [品牌标记](brand/) — MatchCore 与 Samuel 图形
- [重复纹理](patterns/) — 可平铺背景图形

## 边界

这不是 npm 软件包，且通过 `<img>` 引用时无法继承宿主 CSS 主题。

## 许可证

本仓库未声明许可证。
