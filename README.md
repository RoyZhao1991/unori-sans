# 沧循体 / Unori Sans

一套面向中文界面的开源字体。本次预览版提供两个字重。正文用 B，标题和按钮用 C。字体家族在系统中显示为「沧循体试样」或 Unori Sans 02。

[下载 v0.201 预览版](https://github.com/RoyZhao1991/unori-sans/releases/download/v0.201/UnoriSans-0.201.zip) · [发布记录与校验值](https://github.com/RoyZhao1991/unori-sans/releases/tag/v0.201)

| 字重 | 用途 | 桌面字体 | 网页字体 |
|---|---|---|---|
| B · 500 | 正文、辅助信息 | UnoriSans02-B.ttf | UnoriSans02-B.woff2 |
| C · 550 | 标题、按钮 | UnoriSans02-C.ttf | UnoriSans02-C.woff2 |

每档映射 37,879 个 Unicode 字符，其中包括 34,456 个统一汉字和 430 个兼容汉字。未覆盖全部 Unicode 字符。此版本针对横排界面调整了复杂汉字的笔画间隙和两个特殊符号的单行显示。尚未完成 Windows 和专业竖排验证。

## 使用

桌面应用可使用 TTF 文件。网页可将两个 WOFF2 文件放在样式表旁，并按下列方式声明字重。

```css
@font-face {
  font-family: "Unori Sans 02";
  src: url("./UnoriSans02-B.woff2") format("woff2");
  font-weight: 500;
  font-style: normal;
}
@font-face {
  font-family: "Unori Sans 02";
  src: url("./UnoriSans02-C.woff2") format("woff2");
  font-weight: 550;
  font-style: normal;
}
```

## 来源与许可

本字体由沧循体 / Unori Sans 项目发布。字形以 [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc)、[Manrope](https://github.com/google/fonts/tree/main/ofl/manrope) 与[遍黑体](https://github.com/Losketch/Plangothic-Project/releases/tag/V2.9.5795) 为基础，调整了字面、字重、笔画端点、间距和部分字形。

本衍生字体采用 [SIL Open Font License 1.1](OFL.txt) 许可。允许按许可使用、修改和再分发。随附的 [来源说明](NOTICE.txt) 列出上游版权声明，分发字体时请一并保留许可及版权声明。不得单独出售字体文件。

## English

Unori Sans is a Chinese user interface typeface distributed under the SIL Open Font License 1.1. The v0.201 preview includes desktop and web fonts in two weights, 500 for text and 550 for headings and buttons. The release includes the original license notices. See the release page for SHA-256 checksums.
