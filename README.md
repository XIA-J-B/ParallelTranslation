# 页间 Parallel

页间是 Windows 10/11 x64 上的论文对照阅读工具。打开论文后，可以并排阅读原文和译文，选中一句话向 AI 提问，或在页旁写下批注，导出给同事回复。

[![最新 Windows 版本](https://img.shields.io/github/v/release/XIA-J-B/ParallelTranslation?label=Windows)](https://github.com/XIA-J-B/ParallelTranslation/releases/latest)

**[下载 Windows 安装包](https://xia-j-b.github.io/ParallelTranslation/#download)** · [最新版本与更新说明](https://github.com/XIA-J-B/ParallelTranslation/releases/latest) · [官网试读](https://xia-j-b.github.io/ParallelTranslation/)

<!-- release-notes:start -->

## 最新版本 · [v0.1.99](https://github.com/XIA-J-B/ParallelTranslation/releases/tag/v0.1.99)

修复 AI 助读流式输出时文字反复缩回和跳动的问题，并新增实时流式推送。现在普通问答、文章速读与深度分析均可平滑逐字显示，不再因出现数字、引号、公式或小标题而闪退重排；同时修复内置 Command Code Go 通道此前未能实时显示流式正文的问题。

增强引用文章内容提问时的上下文关联。在原文或译文里划选片段提问时，助读除了读取所在完整段落与前后邻段，还会自动补充文中提到的专有缩写、公式和图表定义，并避免多作者长表头截断摘要；直接复制粘贴论文原文或译文到输入框提问、或用中文询问译文里的专有术语，也会自动关联当前论文原文作答，译文引用不再误判无依据。

重构内置轻量阅读 Skill 并大幅加快深度分析与多轮追问速度。深度模式现在默认实时流式直出结构化卡片并自动重建原文引文，不再需要长时间等待同步审稿；如需逐条模型交叉复核，可点击回答下方的“深度核查证据”按需执行。已有历史对话、收藏笔记和 PDF 译文均完整保留，无需重新翻译。

[全部版本记录](https://github.com/XIA-J-B/ParallelTranslation/releases)

<!-- release-notes:end -->

## 安装与更新

首次安装时，从官网下载 x64 安装包并运行。已安装的用户可在「版本与更新」中点击「检查更新」。软件运行时也会每小时检查新版并在后台下载，下载完成后点击「安装并重启」即可升级。本机论文、译文、笔记、设置和阅读记录都会保留。

## 和同事交换论文批注

1. 在原文或译文中选中要讨论的句子，点击「批注」写下问题并保存。之后可以点击页边编号回到这条讨论。
2. 在阅读器右上角点击「导出」，选择原文、译文或双语对照。发 Word 文档时，同事可以在 Word 中回复批注。发 PDF 时，同事可以在 WPS 中回复，也可以在 Zotero 中添加便笺后选择「导出 PDF」。
3. 把同事发回的 PDF 或 DOCX 拖入页间首页。识别到原论文后，选择「合并批注到原论文」，便可在原处查看反馈。遇到无法定位的选区，页间会保留意见和引文，并提示你核对位置。

## 试用与订阅

新账号完成邮箱验证后可免费试用全部会员功能 7 天。同一账号最多授权 4 台设备。翻译和 AI 助读使用你自行配置的模型接口，调用费用由模型服务商另行收取。

| 方案 | 价格 | 开通方式 |
| --- | --- | --- |
| Pro | 10 元 / 30 天 | [购买 Pro 兑换码](https://wzyp.cn/item/l4xdi2)，在软件内开通或续期 |
| MAX 终身版 | 20 元，一次买断 | [购买 MAX 兑换码](https://wzyp.cn/item/yno07i)，在软件内兑换永久权益 |

本仓库提供 Windows 安装包、更新清单和版本记录。开发源码在独立私有仓库维护，软件及第三方组件的许可证和版权声明随安装包提供。
