# MicVoice Sileo 源

GitHub Pages 源地址：<https://facai2025.github.io/micvoice-sileo/>

在 Sileo → 来源 → 右上角 + 中添加该地址，或用 iPhone Safari 打开该地址后点页面上的按钮。

当前包含：

- `MicVoice (RootHide)` 0.1.2 — 核心插件（隐根；支持微信语音导入和 AudioQueue 录音注入）
- `MicVoice (Rootless)` 0.1.2 — 核心插件（无根；支持微信语音导入和 AudioQueue 录音注入）
- `MicVoice UI (RootHide)` 0.1.3 — 可选：悬浮球 + 设置页
- `MicVoice UI (Rootless)` 0.1.3 — 可选：悬浮球 + 设置页

## 微信语音导入

1. 在 Sileo 刷新本源，把 `MicVoice` 核心包更新到 **0.1.2**。
2. 彻底关闭并重新打开微信。
3. 在微信中长按一条语音消息，菜单里会出现 **导入 MicVoice**。
4. 如果这条语音还没有下载到本地，先在微信里点开播放一次，再长按导入。
5. 导入后，微信的 SILK v3 语音会由守护进程自动解码为 WAV 并出现在 MicVoice 曲库里。

导入功能位于核心包，不需要另装 UI 包。SILK 解码器使用 MIT 许可的 [kn007/silk-v3-decoder](https://github.com/kn007/silk-v3-decoder)。

## 虚拟麦克风（微信按住说话）

0.1.2 修复了微信按住说话时虚拟麦克风不生效的问题。旧版只接管了 `AudioUnitRender`，而微信的录音使用 AudioQueue；0.1.2 已接管 AudioQueue 输入回调，在微信编码 SILK 之前把虚拟麦克风数据混入/替换录音缓冲区。

使用方式：

1. 核心包更新到 0.1.2 后，彻底关闭并重新打开微信。
2. 在 MicVoice 里把模式切到 **纯音乐**（只保留导入音频；混音模式会保留真实麦克风）。
3. 在曲库中点击播放，然后在微信里按住说话录音/通话。
4. 当前没有本地监听功能：只点播放时手机扬声器不会响，必须在受支持的 App 里实际录音，虚拟麦克风才会生效。

注意：目前注入名单是微信、QQ、Discord、Telegram、WhatsApp、Zoom、Skype；系统电话、FaceTime 等暂未覆盖。

## 触摸修复说明（UI 0.1.3）

0.1.3 把悬浮球和快捷面板改成各自独立的小窗口，不再使用覆盖全屏的透明窗口；非悬浮球区域的点击和滑动会正常交给当前 App。旧版 0.1.0–0.1.2 的悬浮球窗口会拦截全屏触摸。

如果已经安装旧版并出现整个屏幕点击不了/滑动不了，可以先这样恢复：

1. 强制重启手机。
2. 打开 Dopamine → 设置 → 关闭 **Tweak Injection**。
3. 重新点 Jailbreak，进入“越狱但关闭所有插件”的状态。
4. 打开 Sileo，刷新本源，把 `MicVoice UI` 升级到 0.1.3（或暂时卸载它）。
5. 再回到 Dopamine 打开 Tweak Injection 并重新越狱。

## 其他

- 设置 → MicVoice 内有播放/停止、混音/纯音乐、音乐/麦克风音量、自动闪避、闪避阈值/比例和循环；曲库管理通过设置页按钮打开 Web 控制台。
- 旧的 `debs/` 版本会保留在仓库中，避免 Sileo 缓存索引时出现 404；当前索引只列最新包。
- 本项目是独立实现，不包含 SideVoice 的代码、素材或激活系统。
