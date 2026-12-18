# MicVoice Sileo 源

GitHub Pages 源地址：<https://facai2025.github.io/micvoice-sileo/>

在 Sileo → 来源 → 右上角 + 中添加该地址，或用 iPhone Safari 打开该地址后点页面上的按钮。

当前包含：

- `MicVoice (RootHide)` 0.1.0 — 核心虚拟麦克风插件
- `MicVoice (Rootless)` 0.1.0 — 核心虚拟麦克风插件
- `MicVoice UI (RootHide)` 0.1.2 — 悬浮球 + 设置页（快捷控制/音量/闪避）
- `MicVoice UI (Rootless)` 0.1.2 — 悬浮球 + 设置页（快捷控制/音量/闪避）

核心包与可选 UI 包都对应两种越狱类型。安装/升级 UI 包后需要注销/重启，随后可在 **设置 → MicVoice** 打开入口：可直接播放/停止、切换混音/纯音乐、调整音乐/麦克风音量、自动闪避、闪避阈值/比例和循环；曲库上传/管理在控制台里（设置页按钮会跳转到 Safari 打开，无须输入 IP）。

旧的 `debs/` 版本会保留在仓库中，避免 Sileo 使用缓存索引时下载失效文件；当前索引只列出上面的最新包。若仍看到旧版本，请刷新源。

本仓库只包含 Sileo/APT 静态源文件；`index.html` 是源主页。
