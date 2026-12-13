# YM Music · LX Music 桌面改版 · 项目演变与接手指南

基于 LX Music Desktop 的桌面界面改版。优先核对播放器控件、定时面板和更新来源；上游不等于本分支的发行版。

**接手分支**：[`master`](https://github.com/YM040923/ym-music-desktop/tree/master) · [核对时的文件树 `4bbf45e6`](https://github.com/YM040923/ym-music-desktop/tree/4bbf45e6433509249a7f1d23283b34792da3593a) · 可对照的发行标签：[v2.12.8](https://github.com/YM040923/ym-music-desktop/releases/tag/v2.12.8)

上游：[lyswhut/lx-music-desktop](https://github.com/lyswhut/lx-music-desktop)。以下区分继承能力和本分支的维护记录，原许可及署名见仓库。

早期首页标注的是 v2.12.3；后来的发布记录包含 v2.12.8。排查版本问题时以实际安装版本、发布资产及相应提交为准。

## 为什么这样做

保留原有播放与音乐来源能力，把改动集中在桌面体验。一个重要教训是开发预览和安装后的窗口样式可能不同，外观修复必须在打包版本中复核。

## 关键变化

日期按 Git 记录的 UTC 提交日排列；分支并行时，以对应提交和文件树为准。

### 2026-06-01

- **明确改版身份** · [`3fff3b6`](https://github.com/YM040923/ym-music-desktop/commit/3fff3b6f50d145d10631734311759a275412bf38)  
  重新整理仓库介绍，让用户能区分 YM Music 与 LX 官方应用。
- **独立分发** · [`8b6c519`](https://github.com/YM040923/ym-music-desktop/commit/8b6c5194ba00624c3fbc72c843774ebd69cc980d)  
  将构建资产发往 YM Music 自己的发布入口，避免用户把两个发行源混用。

### 2026-07-07

- **定时面板与发布流程** · [`6676639`](https://github.com/YM040923/ym-music-desktop/commit/667663931434f17482ee2a04b0b7f7c0c4d906ca)  
  改进计时信息的表达，并处理发布流程。
- **安装后样式修正** · [`46d5e13`](https://github.com/YM040923/ym-music-desktop/commit/46d5e13b79b2f90484494e61614e06ee9b309059)  
  播放器在打包环境里出现了控件样式差异。
- **限制详情控件尺寸** · [`2c2b6f2`](https://github.com/YM040923/ym-music-desktop/commit/2c2b6f2d4a2164084e15488d47de075484c27aa1)  
  补充约束，避免详情页的播放控件随样式和布局变化失衡。

### 2026-07-08

- **明确更新来源** · [`4bbf45e`](https://github.com/YM040923/ym-music-desktop/commit/4bbf45e6433509249a7f1d23283b34792da3593a)  
  将更新源固定到 YM Music，升级验收要覆盖从旧安装版升级。

## 从哪里读起

以下链接固定到核对时的版本。开始修改前请比较接手分支的后续变化。

- [`src/main`](https://github.com/YM040923/ym-music-desktop/tree/4bbf45e6433509249a7f1d23283b34792da3593a/src/main)
- [`src/renderer`](https://github.com/YM040923/ym-music-desktop/tree/4bbf45e6433509249a7f1d23283b34792da3593a/src/renderer)
- [`src/renderer-lyric`](https://github.com/YM040923/ym-music-desktop/tree/4bbf45e6433509249a7f1d23283b34792da3593a/src/renderer-lyric)
- [`tests`](https://github.com/YM040923/ym-music-desktop/tree/4bbf45e6433509249a7f1d23283b34792da3593a/tests)
- [`CHANGELOG.md`](https://github.com/YM040923/ym-music-desktop/blob/4bbf45e6433509249a7f1d23283b34792da3593a/CHANGELOG.md)
- [`FAQ.md`](https://github.com/YM040923/ym-music-desktop/blob/4bbf45e6433509249a7f1d23283b34792da3593a/FAQ.md)

## 下一次怎样验证

以 v2.12.8 发布记录为对照，分别看开发环境和安装后界面。核对播放栏、详情页、歌词、定时、搜索及更新入口，确认设置能在重启后保持；打包外观和应用内更新不能只靠网页截图证明。

记录整理于 2026-12-14。本页描述版本证据和建议验证方法，不代表重新构建、部署或验收。
