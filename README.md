# christmas-tree-v17.6（本地版 · 键盘 + 手机访问）

来源：https://github.com/Hwescon/christmas-tree-v17.6 （Grand Luxury Tree v17.6.5，Three.js + MediaPipe 手势控制）

本目录是**离线可运行**的本地部署版：three.js、MediaPipe WASM、手势模型全部放在 `vendor/`，不再依赖 jsdelivr / storage.googleapis。

## 永久公网地址（GitHub Pages）

已经把精简版部署到 GitHub Pages，任何网络（含手机流量）都能直接打开，不需要开电脑服务：

**https://roamwander99.github.io/christmas-tree/**

- 仓库：https://github.com/roamwander99/christmas-tree
- Pages 版本只包含运行所需文件（约 1.8 MB），已去掉用不上的 MediaPipe 手势引擎（17.7 MB）和手势模型（7.5 MB）

## 照片与背景音乐（站点资源）

- `photos/` + `photos/photos.json`：站点自带照片，手机等任何设备都能看到同一批图；清单里按 `{"src":"photos/xx.jpg"}` 排列，改完清单即时生效。
- `music/bgm.mp3`：站点自带背景音乐（120 KB / 15 秒循环）。由 `1111.mp4` 的音轨提取转码而来（原视频是 HEVC + AAC 单声道 42kbps，浏览器 `<audio>` 直接播 MP4 会报 NotSupportedError，所以必须转成 mp3）。
- 自动播放：浏览器普遍禁止无交互自动放声音。页面会先自动尝试一次，被拦截时在顶部显示金色「🔊 点击播放背景音乐」按钮，同时监听首次触摸/点击/按键——任一操作立即开始播放并隐藏提示。用户手动暂停过之后不会再自动恢复。
- 要更新线上版本：改完 `index.html` 后把文件传到仓库即可，1～2 分钟后自动生效

按你的要求，原来那 6 条手势指令已全部改成**键盘快捷键**，摄像头与 MediaPipe 默认不启动（浏览器不会再弹摄像头权限）。服务由 `serve.py` 提供**双栈**（IPv4 + IPv6），同一 Wi-Fi 能开；异地访问用 `tunnel.bat` 开公网隧道。

## 怎么用

双击 **启动圣诞树.bat** → 自动起服务（`[::]:8123`，同时监听 IPv4 / IPv6）并打开电脑浏览器：

- 电脑：`http://127.0.0.1:8123/`
- 同 Wi-Fi 手机：`http://<局域网IP>:8123/`（自动写入 `lan.json`）

需要异地（不在同一个网络）打开时，再双击 **tunnel.bat**，它会开一条 serveo.net 的 SSH 隧道并打印公网地址，同时写进 `lan.json`：

```
PUBLIC (any network): https://xxxxxxxxxxxxxxxx-xxx-xxx-xxx-xx.serveousercontent.com
```

电脑页面右上角点 **📱 手机访问**，弹窗两个标签：

- **同一 Wi-Fi** —— 同一个路由器，扫码直连
- **异地 / 公网** —— 扫这条，手机连任何网络（含流量）都能开

两个二维码都用解码库验证过，扫出来就是 `lan.json` 里对应的地址。

### 异地访问要点

- **临时地址**：每次跑 `tunnel.bat` 都是新域名，脚本会自动更新 `lan.json` 和二维码；电脑关机/断网隧道就断，重新跑一次即可。
- **首次会看到一个 Serveo 警告页**（免费匿名隧道都有），点 **[Continue to Site]** 就进树，之后同域名不再弹。
- 隧道靠 SSH 长连接，`tunnel.bat` 那个窗口要留着，关掉就断。要停隧道就双击 **stop-tunnel.bat**。
- 已实测：公网地址返回 `index.html` 200（79415 字节）、`vendor/three.module.js` 200 且 MIME 为 `text/javascript`，二维码解码内容与 `lan.json` 一致。

### IPv6 直连（有则更快，但不稳）

这台机器的 IPv6 是运营商动态下发的，前缀寿命很短（观察到一个地址约 1 小时就变成 Deprecated 并被替换），所以**不把 IPv6 当作主要异地方案**——地址说变就变。想试直连可以看 `lan.json` 里的 `url6`，手机走流量打开；打不开就回到 `tunnel.bat`。

### 另一条路（更稳但要账号）

整个目录是纯静态的：把 `index.html` + `vendor/` 传到 GitHub Pages / Vercel / Netlify，就有永久 https 地址，不再依赖这台电脑开机。Cloudflare 的临时隧道 `cloudflared tunnel --url http://127.0.0.1:8123` 本该是最省事的方案，但今天这台网络连续 4 次申请都被限流（HTTP 429），暂时用不了。

必须走 http，不能双击 index.html（用 ES Module + 本地 importmap，file:// 下会被浏览器安全策略拦掉）。

## 快捷键

| 按键 | 原手势 | 动作 |
| --- | --- | --- |
| `Space` / `1` | ✋ 张开手掌 | 聚合回圣诞树 |
| `Z` / `2` | ✊ 握拳 | 散开成星云 |
| `X` / `3` | ✌ 比耶 | 抓取照片进特写 |
| `M` / `4` | 👍 只伸拇指 | 背景音乐播放 / 暂停 |
| `+` / `=` | 🤏 捏合前推 | 镜头拉近（z 26–88） |
| `-` | 🤏 捏合后拉 | 镜头拉远（z 26–88） |
| `A` / `[` | 👈 挥手向左 | 上一张照片 |
| `D` / `]` | 👉 挥手向右 | 下一张照片 |
| `↑ ↓ ← →` | 手掌平移 | 绕 X / Y 轴手动旋转树 |
| `H` | — | 显示 / 隐藏左侧面板 |
| `F` | — | 全屏 |

数字小键盘的 `+` / `-` 同样有效。焦点在输入框里时快捷键自动让位，不会误触发。

## 其他操作

- 左侧「场景定制」：祝福语录两行文字、5 种字体风格、大小/颜色、背景音乐、音量、粒子密度、雪花数量与速度
- 左侧「交互中控」：聚合 / 散开 / 抓取照片按钮、旋转速度
- 左侧「资源管理」：上传照片当装饰球、上传 mp3 当背景音乐、管理照片、上一张 / 下一张
- 鼠标拖动可自由旋转视角，滚轮缩放

照片顺序按树上的方位角排序（绕 Y 轴一周的顺序），所以 `A` / `D` 会像转圈一样一张张过，不会乱跳。

## 想恢复手势

`index.html` 的 `init()` 里有一行被注释掉的 `initMediaPipe();`，取消注释即可恢复摄像头与手势识别（手势引擎代码仍在，阈值在 `classifyHand()` / `processGestures()` 里）。当前手势分类器只保留 ✋ 张开 / ✊ 握拳 / 👋 横向挥手三种。

## 手机上的操作

手机端会自动切成竖屏布局：左侧面板收成底部抽屉（点 ⚙ 展开 / 收起），屏幕底部有一排按钮：

| 按钮 | 动作 |
| --- | --- |
| 🎄 聚合 | 聚合回圣诞树 |
| ✨ 散开 | 散开成星云 |
| 🖼 抓图 | 抓一张照片进特写 |
| ◀ 上张 | 上一张照片 |
| ▶ 下张 | 下一张照片 |
| ⚙ 设置 | 展开左侧面板（音乐、粒子、上传照片都在这） |

手势方面：单指拖动旋转树，双指捏合缩放镜头（对应桌面端的 `+` / `-` 范围 26–88）。

## 目录

```
index.html              主页面（CDN 已改本地 ./vendor/，手势改键盘）
启动圣诞树.bat           一键启动（[::]:8123）+ 打开电脑浏览器 + 打印地址
tunnel.bat              开公网隧道（serveo.net），打印异地地址并写入 lan.json
stop-tunnel.bat         停止公网隧道
tunnel.ps1              隧道脚本本体（ASCII）
allow-firewall.bat      放行 8123 入站（需要 UAC，一次即可）
launch.ps1              启动脚本本体（ASCII，避免 PowerShell 编码问题）
serve.py                双栈静态服务器（IPv4 + IPv6，并修正 .mjs 的 MIME）
lan.json                启动/开隧道时自动写入的地址，二维码读的就是它
vendor/three.module.js  three.js r160
vendor/addons/          three.js 官方 addons（postprocessing / RoomEnvironment 等）
vendor/mediapipe/       @mediapipe/tasks-vision 0.10.3（vision_bundle.mjs + wasm）
vendor/models/          hand_landmarker.task 手势模型（7.8 MB，当前不加载）
vendor/qrcode/          qrcode-generator 1.4.4（本地，离线生成二维码）
index.html.bak          改动前的原始文件备份
gesture-test.mjs        手势分类器几何单测
cdp-test.mjs / key-test.mjs  桌面快捷键 CDP 回归脚本
mobile-test.mjs / grab-test.mjs / qr-shot.mjs  手机布局、抓图、二维码截图脚本
```

字体仍从 Google Fonts 取（Cinzel / Great Vibes / Monoton / Abril Fatface / 马善政毛笔），断网时自动回退系统字体，画面不受影响。

## 改端口

`launch.ps1` 和 `tunnel.ps1` 开头都有 `$port = 8123`，两处一起改（`启动圣诞树.bat` / `tunnel.bat` 不用动）。