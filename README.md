# MicVoice Sileo 源

GitHub Pages 源地址：<https://facai2025.github.io/micvoice-sileo/>

在 Sileo → 来源 → 右上角 + 中添加该地址，或用 iPhone Safari 打开该地址后点页面上的按钮。

当前包含：

- `MicVoice (RootHide)` 0.1.4 — 全局虚拟麦克风核心包（隐根）
- `MicVoice (Rootless)` 0.1.4 — 全局虚拟麦克风核心包（无根）
- `MicVoice UI (RootHide)` 0.1.4 — 可选：悬浮球 + 设置页
- `MicVoice UI (Rootless)` 0.1.4 — 可选：悬浮球 + 设置页

## 自动按住说话（核心 0.1.4 新增）

在微信或陌陌的聊天输入页：

1. 保持微信/陌陌在前台，停留在有「按住说话」的聊天页。
2. 用 MicVoice 悬浮球打开快捷面板（**不要用系统设置页或 Safari 控制台**；那些页面在前台时微信/陌陌在后台，无法自动控制录音按钮）。
3. 点「播放」：后台守护进程广播命令，前台 App 自动开始录音。
4. 点「停止」：自动松开录音；如果关闭了循环，音轨自然播放完时也会自动松开。
5. 微信会自动从键盘模式切到「按住说话」；陌陌需要你先切到「按住说话」模式。
6. 本地监听默认开启；测试时建议戴耳机，避免声音回授。

说明：这版是通过微信/陌陌自己的录音入口实现的 App 级自动化，当前只适配微信 `com.tencent.xin` 和陌陌 `com.wemomo.momoappdemo1`；如果它们更新后修改了内部私有方法，需要适配。系统电话等在 mediaserverd/CallKit 服务进程内采集的路径仍未覆盖。

## 升级步骤（从 0.1.3 升级）

1. 在 Sileo 刷新本源，把 `MicVoice` 核心包升级到 **0.1.4**。
2. **注销/重启 SpringBoard（或重启设备）**，让所有 App 重新加载核心插件。
3. 彻底关闭并重新打开微信；打开陌陌。
4. 在目标 App 的聊天页用悬浮球测试自动按住说话。

## 微信语音导入、全局注入和本地监听

- 核心 0.1.3 起使用全局过滤（`Bundles=com.apple.UIKit` + `Classes=UIApplication`），所有加载 UIKit 的 App 自动注入，不再逐个添加白名单。
- 支持 `AudioUnitRender`、`AudioQueueNewInput` 和 arm64 的 `AudioQueueNewInputWithDispatchQueue`；wechat 的 SILK 语音可长按导入并转为 WAV。
- 点播放默认从手机扬声器本地监听试听，可在 **设置 → MicVoice** 或控制台关闭。
- 微信语音导入后，如果当前没有在播放，新曲目会自动设为当前曲目。

## 触摸修复

UI 0.1.3 起悬浮球改为两个独立小窗口，不再覆盖全屏拦截触摸。若还装着 UI 0.1.2，请先升级到 0.1.4 或卸载。

## 其他

- 设置 → MicVoice 可控制播放/停止、模式、音量、闪避、循环、本地监听，并打开 Web 控制台。
- 旧 `debs/` 版本保留以避免 Sileo 缓存索引出现 404；当前索引只列最新包。
- 本项目为独立实现，不包含 SideVoice 的代码、素材或激活系统。
