# AI 剪辑资源记录

收集用 AI 处理现成视频、制作字幕，以及用代码制作动效和短片的资源。首批从口播和录屏后期开始，再整理 Claude 视频案例、提示词和可拆解的工程。

[口播与录屏剪辑](#口播与录屏剪辑) · [案例与提示词](#案例与提示词) · [动效模板与工程](#动效模板与工程)

## 口播与录屏剪辑

### video-editor · 口播粗剪

- **适用场景**　手头已有 MP4、MOV 或 MKV，想先缩短停顿、删掉口误和重讲。
- **怎么用**　让 Skill 准备带时间戳的转录，再由 Agent 提出剪辑计划。复核删减理由和接缝后，导出新视频。上游当前文档注明首次语音转录使用阿里云百炼 DashScope，已有中间产物后的审查和渲染可离线执行。
- [GitHub · oil-oil/video-editor](https://github.com/oil-oil/video-editor)

### screen-studio-editor · 录屏工程剪辑

- **适用场景**　手头有 Screen Studio 原生工程，想清理停顿、误讲或重复，或者把补录插回工程。
- **怎么用**　可以只清停顿，也可以先让 Agent 给出质量剪辑报告，核对后再应用到工程。上游当前文档注明 macOS 下运行，质量剪辑默认使用百炼做语音识别，可显式选择本地 Whisper 或 MLX Whisper。
- [GitHub · oil-oil/screen-studio-editor](https://github.com/oil-oil/screen-studio-editor)

### oil-subtitle · 中文字幕校对与烧录

- **适用场景**　已经剪好视频，需要逐句校对、有时间轴的字幕文件或带字幕成片。
- **怎么用**　用百炼转录并断句，在本地字幕编辑器预览、修改，再导出 SRT、ASS 或烧录 MP4。也可把审校后的中文字幕翻成保留时间轴的英文 SRT。早期 screen-studio-editor 笔记里提到的成片字幕功能，按现行文档使用这个独立仓库。
- [GitHub · oil-oil/oil-subtitle](https://github.com/oil-oil/oil-subtitle)

## 案例与提示词

### Awesome Opus 5.5 Videos · 从成片找提示词

- 收录动态图形、讲解动画、3D 场景和互动作品。想研究同一个需求如何写成提示词，可以从成片找作者公开的原提示词。作者未公开提示词的条目提供原帖。
- [GitHub · yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos)

### Awesome Claude Videos · 按模型与工作流查案例

- 收录 Opus 5.5 和 Fable 5.2 等案例，附原帖和部分公开提示词。适合横向看 Blender、Three.js、Remotion 等不同做法，以及作者披露的工作流。
- [GitHub · athemeroy/awesome-claude-5-5-videos](https://github.com/athemeroy/awesome-claude-5-5-videos)

### Opus 5.5 Video Prompts · 中文导读与提示词索引

- 用中文整理公开案例，附可复制的原始提示词和出处。想观察一句话需求与详细分镜要求分别怎么写，可以从提示词速查页开始。
- [GitHub · joeseesun/opus-video-prompts](https://github.com/joeseesun/opus-video-prompts)

## 动效模板与工程

### Lemo-Opuscar · 先看样片再选风格

- 给编程助手使用的视频制作 Skill。中文画廊可以先看风格样片，选好风格后，把自己的故事、片长和素材交给 Agent。上游 README 当前列出 99 种风格。
- [中文画廊](https://lemomo-ai.github.io/lemo-opuscar/zh/) · [GitHub · lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

### 15 Motion Design Styles · 15 支 MG 动效样片

- 每个风格对应一支 10 秒短片，附风格说明、完整提示词和源码。适合对照看线稿、等距视角和竖屏综艺等风格如何安排镜头与声音。
- [在线观看](https://vincentwei1021.github.io/mg-styles-15/) · [GitHub · Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15)

### pdoom-video · 逐词卡拉 OK 歌词 MV

- 一份完整的 Three.js MV 工程。可以从词级时间戳、节拍分析和时间轴看它如何让字幕、镜头切换跟上歌曲。上游提供浏览器预览和本地渲染说明，含 4K60 导出选项。
- [GitHub · mexicat/pdoom-video](https://github.com/mexicat/pdoom-video)

### PDoomVideo · 同一首歌的手绘动画 MV

- 用 p5.js 和 p5.brush 做的另一支 MV。适合和上一个工程对照看同一段歌词可以怎么分镜，也可以直接读仓库里的分镜和动画规范。
- [GitHub · JohnHeibel/PDoomVideo](https://github.com/JohnHeibel/PDoomVideo)

### Claude Animation Base · 手绘角色动画起步包

- 从 PDoomVideo 延伸出来的起步工程，内含角色表情、姿势、场景示例和动画指南。适合从一个小场景改起，观察表情切换、手绘线条和镜头过渡怎么实现。
- [GitHub · JohnHeibel/ClaudeAnimationBase](https://github.com/JohnHeibel/ClaudeAnimationBase)

## 来源

口播与录屏部分的收录线索来自小红书博主「oil欧呦」的两篇开源分享。功能、依赖与数据流向按各项目上游文档记录。首批条目于 2026-12-14 核对仓库及说明，实际剪辑与渲染效果待试用。
