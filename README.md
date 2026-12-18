# MicVoice Sileo 源

GitHub Pages 源地址：<https://facai2025.github.io/micvoice-sileo/>

在 Sileo → 来源 → 右上角 + 中添加该地址，或用 iPhone Safari 打开该地址后点页面上的按钮。

当前包含：

- `MicVoice (RootHide)` 0.1.3 — 全局虚拟麦克风核心包（隐根）
- `MicVoice (Rootless)` 0.1.3 — 全局虚拟麦克风核心包（无根）
- `MicVoice UI (RootHide)` 0.1.4 — 可选：悬浮球 + 设置页
- `MicVoice UI (Rootless)` 0.1.4 — 可选：悬浮球 + 设置页

## 核心 0.1.3：整机 App 级全局注入

不再维护逐个 App 的注入白名单。插件过滤器使用 `Bundles = com.apple.UIKit` + `Classes = UIApplication`，所有加载 UIKit 的 App 都会自动加载插件，包括微信、QQ、陌陌、FaceTime 等，以及系统自带 App。

- 同时接管 `AudioUnitRender`、`AudioQueueNewInput`；arm64 切片还接管 `AudioQueueNewInputWithDispatchQueue`。
- 只有在 App 实际开始录音时才会连接守护进程，不会让每个 App 启动就占用音频客户端。
- 系统音频服务进程（mediaserverd/CallKit）内的采集仍不在当前 App 级注入范围内；部分蜂窝电话场景可能仍使用真实麦克风。
- 0.1.3 修正守护进程版本号；微信导入后如果当前没有播放，新曲目会自动成为当前曲目。

## 升级步骤

1. 在 Sileo 刷新本源，把 `MicVoice` 核心包升级到 **0.1.3**。
2. 若安装了 `MicVoice UI`，升级到 **0.1.4**（新增本地监听开关）。
3. **注销/重启 SpringBoard（Sileo 里点 Respring 或重启设备）**，让所有 App 重新加载全局插件；然后彻底关闭并重新打开要测试的 App。
4. 在 MicVoice 里把模式切换到 **纯音乐**（替换真实人声；混音模式会保留人声）。
5. 点曲目上的播放。默认会从手机扬声器本地试听，并在 App 录音时把同一音频送入虚拟麦克风。
6. 在微信按住说话/通话，或在陌陌/其他 App 使用麦克风。

> 本地监听默认开启；如果想静音，可以在 **设置 → MicVoice** 或控制台关闭“本地监听”。在通话/录音时若出现回声，建议关闭本地监听或使用耳机。

## 微信语音导入

1. 更新核心包后注销/重启，再彻底关闭并重新打开微信。
2. 长按微信语音消息 → **导入 MicVoice**。
3. 如果语音还没下载，先点开播放一次再长按导入。
4. 导入后守护进程会把 SILK v3 转成 WAV 加入曲库，并自动设为当前曲目（没有在播放时）。

SILK 解码器使用 MIT 许可的 [kn007/silk-v3-decoder](https://github.com/kn007/silk-v3-decoder)。

## 触摸修复说明（UI 0.1.4 包含）

0.1.3 起，悬浮球和快捷面板是各自独立的小窗口，不再使用覆盖全屏的透明窗口。如果仍安装旧版 UI 0.1.2 并出现整个屏幕点不了，请先强制重启，在 Dopamine 关闭 Tweak Injection 后重新越狱进入 Sileo，把 UI 升级到 0.1.4 或卸载它，再重新打开 Tweak Injection。

## 其他

- 设置 → MicVoice 可控制播放/停止、混音/纯音乐、音乐/麦克风音量、自动闪避、闪避阈值/比例、循环、本地监听，并可打开 Web 控制台。
- 旧的 `debs/` 版本会保留，避免 Sileo 缓存索引时出现 404；当前索引只列最新包。
- 本项目为独立实现，不包含 SideVoice 的代码、素材或激活系统。
