# MicVoice Sileo 源

已发布到 GitHub Pages，可长期使用，不再依赖本机服务：

- Sileo 源：<https://facai2025.github.io/micvoice-sileo/>
- GitHub 仓库：<https://github.com/facai2025/micvoice-sileo>

`sileo/repo/` 是本地生成脚本生成的 flat repo 内容；GitHub 仓库根目录对应它（另含 README.md 和 `.nojekyll`）。

## 在 Sileo 中添加

1. 打开 Sileo → 来源 → 右上角 `+`，粘贴 `https://facai2025.github.io/micvoice-sileo/`。
2. 刷新后可以看到六个包：
   - `MicVoice (RootHide)` 0.2.3 —— 核心虚拟麦克风插件（隐根；全局注入所有 UIKit App，含本地监听试听、微信语音长按导入、微信/陌陌自动按住说话）
   - `MicVoice (Rootless)` 0.2.3 —— 核心虚拟麦克风插件（无根；全局注入所有 UIKit App，含本地监听试听、微信语音长按导入、微信/陌陌自动按住说话）
   - `MicVoice UI (RootHide)` 0.1.4 —— 悬浮球 + 设置页（播放/模式/音量/闪避/本地监听，隐根；已修复触摸拦截）
   - `MicVoice UI (Rootless)` 0.1.4 —— 悬浮球 + 设置页（播放/模式/音量/闪避/本地监听，无根；已修复触摸拦截）
- `MomoBless (RootHide)` 0.4.9 —— 陌陌祝福群发（文字/图片；隐根）
- `MomoBless (Rootless)` 0.4.9 —— 陌陌祝福群发（文字/图片；无根）
3. 先安装对应的核心包；需要设置入口或悬浮球时，再安装对应的 UI 包。
4. 安装 UI 包后会依赖 PreferenceLoader，并需要注销/重启（或 Sileo 里点 Respring）才能加载。
5. 加载后打开 **设置 → MicVoice**：可以查看状态、播放/停止、切换混音/纯音乐，并一键打开曲库控制台；不需要手动输入 IP 地址。如果入口没马上出现，彻底关闭再重新打开设置 App。
6. 核心包 0.2.3：更新核心包后**注销/重启 SpringBoard**，让所有 App 重新加载全局插件；然后彻底关闭并重新打开微信。微信语音导入：长按一条语音消息 → **导入 MicVoice**（如果语音还没下载，先在微信里点开播放一次）。核心包内置 SILK v3 解码器（MIT，来自 kn007/silk-v3-decoder），并同时接管 AudioUnitRender 与 AudioQueue 录音链路。0.2.2 修复了陌陌发送语音开头残留真实麦克风原声/卡顿（缩短陌陌输入缓冲区，并从源音频首帧注入），以及自动按住说话过期通知误触录制的问题；陌陌仍请先切到“按住说话”模式。
7. 核心 0.1.3 起不再需要逐个 App 加白名单：过滤器使用 UIKit + UIApplication，微信、QQ、陌陌、FaceTime 等所有加载 UIKit 的 App 都会自动加载插件；在 App 里实际录音时才会连接守护进程。若某个系统功能直接在 mediaserverd/CallKit 服务里采集麦克风（例如部分蜂窝电话），仍需后续系统服务层注入。
8. 点“播放”会默认本地监听试听；可在 **设置 → MicVoice** 或控制台关闭“本地监听”。导入微信语音后，如果当前没有在播放，新曲目会自动设为当前曲目。
9. 自动按住说话（核心 0.2.3）：在微信/陌陌聊天输入页用悬浮球点播放/停止，会自动开始/结束「按住说话」；微信会自动切到按住说话模式，陌陌要先切到按住说话。目标 App 必须在前台；用设置页或 Safari 控制台时目标 App 在后台，不能自动按住。

## MomoBless

本源现在也包含 MomoBless 0.4.9（陌陌祝福群发，文字/图片）。完全独立的 MomoBless 源仍是 <https://facai2025.github.io/momobless-sileo/>。

## 0.2.3 修复

- 陌陌自动按住说话在播放结束后会等源音频尾部全部注入再释放，修复“最后一秒没听到”。
- Web 控制台的“陌陌尾音补偿”可在 0–2000ms 调整，默认 150ms。
## 更新源内容

核心包用 `python build.py` 构建，UI/设置包用 `python ui/build.py` 构建；然后：

```powershell
python sileo/build_repo.py
```

把 `sileo/repo/` 里的文件上传/推送到 GitHub 仓库根目录（保持相对路径不变）即可。源地址不用改。

构建时会保留 `dist/` 里已有的旧版 `MicVoice_*.deb` / `MicVoiceUI_*.deb`（不写入当前 Packages 索引），避免 Sileo 使用旧缓存索引时出现 404。

## 本地开发（可选）

```powershell
python -m http.server 8096 --bind 0.0.0.0 --directory sileo/repo
```

局域网地址为 `http://<电脑局域网IP>:8096/`。正式使用请用上面的 GitHub Pages 地址。
