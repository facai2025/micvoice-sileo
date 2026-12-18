# MicVoice Sileo 源

GitHub Pages 源地址：<https://facai2025.github.io/micvoice-sileo/>

在 Sileo → 来源 → 右上角 + 中添加该地址，或用 iPhone Safari 打开该地址后点页面上的按钮。

当前包含：

- `MicVoice (RootHide)` 0.1.0 — 核心虚拟麦克风插件
- `MicVoice (Rootless)` 0.1.0 — 核心虚拟麦克风插件
- `MicVoice UI (RootHide)` 0.1.3 — 悬浮球 + 设置页（0.1.3 修复触摸拦截）
- `MicVoice UI (Rootless)` 0.1.3 — 悬浮球 + 设置页（0.1.3 修复触摸拦截）

0.1.3 把悬浮球和快捷面板改成各自独立的小窗口，不再使用覆盖全屏的透明窗口；非悬浮球区域的点击和滑动会正常交给当前 App。旧版 `0.1.0`–`0.1.2` 的悬浮球窗口会拦截全屏触摸。

如果已经安装旧版并出现整个屏幕点击不了/滑动不了，可以先这样恢复：

1. 强制重启手机（Face ID 机型：音量加、音量减、长按侧边键；其他机型长按电源键）。
2. 打开 Dopamine → 设置 → 关闭 **Tweak Injection**。
3. 重新点 Jailbreak，进入“越狱但关闭所有插件”的状态。
4. 打开 Sileo，刷新本源，把 `MicVoice UI` 升级到 0.1.3（或暂时卸载它）。
5. 再回到 Dopamine 打开 Tweak Injection 并重新越狱。

更完整的功能说明：设置 → MicVoice 内有播放/停止、混音/纯音乐、音乐/麦克风音量、自动闪避、闪避阈值/比例和循环；曲库管理通过设置页按钮打开 Web 控制台。

旧的 `debs/` 版本会保留在仓库中，避免 Sileo 缓存索引时出现 404；当前索引只列最新包。
