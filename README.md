[English](README.en.md) | **简体中文**

# DOT · 一键盲文打印

DOT（Directly Optimized TactileDots）把文字转成可 3D 打印的凸点盲文标签。输入汉字、拉丁字母、数字或常用符号，预览点阵、核对读音，再导出 G-code 或 STL。

| 版本 | 怎么用 | 下载与说明 |
|---|---|---|
| **Windows 单机版 V1.25** | 下载后双击运行。适用于 Windows 10 / 11（64 位），无需安装 Python，可完全离线。 | [下载 DOTv1.25.exe](https://github.com/raymondzoufangzhen/DOT/releases/download/v1.25/DOTv1.25.exe) · [发行说明](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.25) |
| **Python 网页版 V1.3** | 打开已部署的 DOT 服务即可使用。GitHub 发行为浏览器前端快照，转写和导出需要同源 Python 后端。 | [独立发行页](https://github.com/raymondzoufangzhen/DOT/releases/tag/v1.3) · WorkBuddy 在线地址待验证 |

## 打印第一枚标签

1. 打开 DOT，在「设置」选择实际使用的打印机，并核对喷嘴和热床温度。默认 **240 °C / 75 °C** 用于 PETG，换材料时请按实际情况调整。
2. 输入文字，检查实时点阵和疑义读音。Windows 版可直接编辑拼音；网页端可选择候选读音。若热床放不下完整标签，先核对预览中保留的部分。
3. 导出 **G-code** 或 **STL**。G-code 用于与该配置相符的打印机；STL 可交给切片软件继续处理。
4. 首次上机前核对实际固件的启动和结束宏、小样试打，并检查凸点是否清晰可摸读。

## 本轮更新

- **V1.25 单机版**保留原来的弹窗设置、机型选择和逐字拼音交互。同步已核对的 GF 0019-2018 §12 分词规则，例如「研究｜研究」「无缝｜钢管」。热床超限时从最长文本前缀开始重转，并同时检查宽度与深度。
- **V1.3 网页版**采用 Python 服务端转写和文件生成。输入自动刷新预览，设置收在弹窗，截断时会在导出前请求确认。GitHub ZIP 包只含浏览器资源及说明，双击 `index.html` 无法独立转写。在线地址验证后另行公布。

## 机型与适用范围

- 内置 **239 个机型配置**，主要面向 Klipper 和仓库列明的拓竹机型。Klipper 的 `printer.cfg` 须启用 `[gcode_arcs]` 和 `[exclude_object]`；生成方案使用 0.4 mm 喷嘴。Marlin、RepRapFirmware 不在当前支持范围。
- 机型预设、文件结构校验与实体打印分别验证。使用新机型或新固件前，先核对宏和可打印范围。支持国标尺寸与大点尺寸。
- 若有问题，请在 [Issues](https://github.com/raymondzoufangzhen/DOT/issues) 附上版本、机型、固件、复现步骤及相关宏定义。

## 项目资料与历史

- [双语项目演示](https://raymondzoufangzhen.github.io/DOT/DOT_Swiss_EN.html)
- [V1.23 拼音交互文档](docs/README-v1.23.md) · [V1.22 机型与宏核对](docs/README-v1.22.md) · [全部历史发行](https://github.com/raymondzoufangzhen/DOT/releases)

## 许可

DOT 为闭源软件，版权保留。个人学习、教学等非商业用途可免费使用；允许免费分享未经修改的副本。禁止再分发修改版、反编译、反向工程或商业使用，完整条款以 [LICENSE](LICENSE) 为准。
