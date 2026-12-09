# Sylvan Blue

基于 [Oddyti 的 Sylvan](https://github.com/oddyti/sylvan) 的 Typora 1.x 主题，针对 macOS 阅读、技术文档和 A4 打印调整。单个 CSS 文件即可使用。

- 浅色与深色各有一套蓝色配色。焦点、链接和选区分开处理，系统「增强对比度」开启时会加深链接或加强表格边界。
- 正文优先使用苹方（PingFang SC），再回退到系统字体。代码优先使用 SF Mono 和 Menlo，中文字符回退到苹方。主题使用本机字体。
- 标题通过字号、字重和段落间距区分层级。表格使用浅色表头、隔行底色和细横线，保留 Markdown 的列对齐。表格中的路径和行内代码使用等宽字体，可以随列宽换行。
- PDF 和打印使用白底深色文字、灰阶表头和网格。macOS 上的 Typora 1.14.15 导出长表时，表头只在首页显示，多行单元格有时会跨页。屏幕上限高滚动的代码块会完整导出。

表格的隔行底色参考 AppKit 的 [alternatingContentBackgroundColors](https://developer.apple.com/documentation/appkit/nscolor/alternatingcontentbackgroundcolors)，边界和分隔线参考 [gridColor](https://developer.apple.com/documentation/appkit/nscolor/gridcolor) 的用途。设计也参考 Apple 的 [色彩](https://developer.apple.com/design/human-interface-guidelines/color)、[排版](https://developer.apple.com/design/human-interface-guidelines/typography)和[列表与表格](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)指南。

## 安装

1. 下载 [sylvan-blue.css](https://raw.githubusercontent.com/Amayakite/sylvan-blue/main/sylvan-blue.css)。
2. 在 Typora 中打开「偏好设置 → 外观 → 打开主题文件夹」，放入下载的 CSS 文件。
3. 重启 Typora，在「主题」菜单选 **Sylvan Blue**。要随系统切换外观，可将浅色与深色主题都设为 Sylvan Blue。
4. 在「偏好设置 → 导出 → PDF」选择 A4。需要固定导出主题时，可在同一处选择 Sylvan Blue。

## 维护

配置集中在 [sylvan-blue.css](sylvan-blue.css) 的开头。调整蓝色用 `--accent-color` 和 `--link-color`，调整表格分隔线用 `--table-grid`、`--table-outline` 和 `--table-header-line`。灰阶网格及分页规则在文件末尾的 `@media print`。替换主题文件后，重启 Typora 以载入更改。

上游来源为 [Sylvan](https://github.com/oddyti/sylvan/tree/5fa5e5a)，沿用原项目的 [MIT 许可证](LICENSE)。
