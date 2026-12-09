# Sylvan Blue

基于 [Oddyti 的 Sylvan](https://github.com/oddyti/sylvan) 的 Typora 1.x 主题，针对 macOS 阅读、技术文档和 A4 打印调整。单个 CSS 文件即可使用。

- 浅色与深色各有一套蓝色配色。焦点、链接和选区分开处理，系统「增强对比度」开启时会加深链接或加强表格边界。
- 正文优先使用苹方（PingFang SC），再回退到系统字体。代码优先使用 SF Mono 和 Menlo，中文字符回退到苹方。主题使用本机字体。
- 表格用较深的表头、隔行底色、细横竖分隔线和稍强的外边线建立层次。支持 Markdown 的列对齐。
- PDF 和打印使用白纸深字、灰阶表头和网格。长表可以在行之间分页。Typora 1.14.15 的 macOS PDF 导出可能只在首个表格页显示表头。屏幕上限高滚动的代码块会完整导出。

表格的隔行底色参考 AppKit 的 [alternatingContentBackgroundColors](https://developer.apple.com/documentation/appkit/nscolor/alternatingcontentbackgroundcolors)，边界和分隔线参考 [gridColor](https://developer.apple.com/documentation/appkit/nscolor/gridcolor) 的用途。设计也参考 Apple 的 [色彩](https://developer.apple.com/design/human-interface-guidelines/color)、[排版](https://developer.apple.com/design/human-interface-guidelines/typography)和[列表与表格](https://developer.apple.com/design/human-interface-guidelines/lists-and-tables)指南。

## 安装

1. 下载 [sylvan-blue.css](https://raw.githubusercontent.com/Amayakite/sylvan-blue/main/sylvan-blue.css)。
2. 在 Typora 中打开「偏好设置 → 外观 → 打开主题文件夹」，放入下载的 CSS 文件。
3. 重启 Typora，在「主题」菜单选 **Sylvan Blue**。要随系统切换外观，可将浅色与深色主题都设为 Sylvan Blue。
4. 在「偏好设置 → 导出 → PDF」选择 A4。需要固定导出主题时，可在同一处选择 Sylvan Blue。

## 维护

配置集中在 [sylvan-blue.css](sylvan-blue.css) 的开头。调整蓝色用 `--accent-color` 和 `--link-color`，调整表格边框用 `--table-grid`、`--table-outline` 和 `--table-header-line`。灰阶及分页规则在文件末尾的 `@media print`。在 Typora 中试改时，重新切换主题即可看更新。

上游来源为 [Sylvan](https://github.com/oddyti/sylvan/tree/5fa5e5a)，沿用原项目的 [MIT 许可证](LICENSE)。
