<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel</h1>
  <p>给 Google Antigravity 用的轻量像素风 Gemini 娘主题插件。<br/>圣诞和冬日两套雪景，明暗各一套，右下角还带了只小猫或小白狐。</p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
</div>

<p align="center">
  <img src="docs/chat-preview.png" alt="Gemini-chan Pixel 对话页预览" width="100%" />
</p>

<p align="center"><sub>对话页实景：左边收起 Overview，右边展开 Overview。</sub></p>

## 里面有什么

- 两套雪景，深色和浅色都有：圣诞（`Gemini Noel`，暖色灯串、驯鹿雪橇、小三花猫）和冬日（`Gemini Winter`，极光、雪地、小白狐）。
- 每隔 22 秒左右，Gemini 娘会走过去摸一下旁边的小猫或白狐，摸完站回原位。觉得晃眼就换 `Quiet` 版，只剩呼吸、眨眼和慢摇尾巴。
- 去掉了硬边框和竖线，粉彩底色，长时间看字、写代码都很柔和。
- 照着真实窗口尺寸摆的位置：底下一整条雪坡遮住输入框下沿的缝隙；开关右上角 Overview 时，礼物盒、拐杖糖、雪兔和冰灯会完整藏入或露出输入框两侧。
- 轻量原生插件，运行时仅加载当前预设那 2 张动图，随时可以在设置里切回 `Default`。

## 安装

把下面这句话发给你的 Antigravity（或者别的 Agent），装完去 **Settings > Appearance > Preset** 选一套即可：

```text
帮我安装 Antigravity 主题插件 https://github.com/blycr/antigravity-theme-gemini-chan（默认装完整包；如果我指定了圣诞、冬日、摸头或 Quiet 版，就去 Releases 下对应压缩包），放到 ~/.gemini/config/plugins/gemini-pixel-noel。
```

<details>
<summary>手动安装（Release 压缩包 / CLI / git）</summary>

### 从 [Releases](https://github.com/blycr/antigravity-theme-gemini-chan/releases/latest) 下载压缩包

选一个压缩包，把里面的 `gemini-pixel-noel` 文件夹解压到 `~/.gemini/config/plugins/`（Windows：`%USERPROFILE%\.gemini\config\plugins\`）。所有包共用同一个目录名，换包直接覆盖原目录，插件列表里始终保持一张卡片。

| 压缩包 | 包含预设（深浅成对） | 体积 |
| :--- | :--- | :---: |
| `gemini-chan-pixel-full-v4.0.0.zip` | 全部 8 套 **（推荐）** | `9.8 MiB` |
| `gemini-chan-pixel-noel-v4.0.0.zip` | 圣诞 4 套（`Noel` + `Noel Quiet`） | `4.3 MiB` |
| `gemini-chan-pixel-winter-v4.0.0.zip` | 冬日 4 套（`Winter` + `Winter Quiet`） | `5.5 MiB` |
| `gemini-chan-pixel-headpat-v4.0.0.zip` | 摸头 4 套（`Noel` + `Winter`） | `8.1 MiB` |
| `gemini-chan-pixel-quiet-v4.0.0.zip` | 安静 4 套（`Noel Quiet` + `Winter Quiet`） | `4.0 MiB` |

### CLI 或 git 克隆（完整包）

```bash
agy plugin install https://github.com/blycr/antigravity-theme-gemini-chan
```

```bash
# macOS / Linux
git clone https://github.com/blycr/antigravity-theme-gemini-chan.git ~/.gemini/config/plugins/gemini-pixel-noel
```

```powershell
# Windows PowerShell
git clone https://github.com/blycr/antigravity-theme-gemini-chan.git "$env:USERPROFILE\.gemini\config\plugins\gemini-pixel-noel"
```

装完若暂时没刷出来，刷新或重启一次客户端即可。

</details>

## 预设

| 预设 | 深浅色 | 画面内容 |
| :--- | :--- | :--- |
| `Gemini Noel` | 都有 | 彩灯、雪橇、礼物盒与拐杖糖、小三花猫（约 22 秒摸一次头） |
| `Gemini Noel Quiet` | 都有 | 同款画面，纯待机陪伴 |
| `Gemini Winter` | 都有 | 极光、雪地、雪兔与冰灯、小白狐（约 22 秒摸一次头） |
| `Gemini Winter Quiet` | 都有 | 同款画面，纯待机陪伴 |

## 更多截图

**主页**（按客户端自带的上下渐隐遮罩模拟）：

![主页明暗双模式预览](docs/home-preview.png)

**摸头关键帧**（3 倍放大）：

![摸头关键帧](docs/headpat-keyframes.png)

**地面和雪面衔接**（3 倍放大）：

![地面与雪坡细节](docs/ground-contact-detail.png)

## 说明

- 官方壁纸仅播放循环动图，想要更安静的画面直接选 `Quiet` 版即可。
- 设了主页壁纸后，客户端自带的问候语胶囊会固定显示，因此把主景放在上方天空，小镇挪到了胶囊下面。
- 随时可以在 **Settings > Appearance > Preset** 里切回 `Default`。

<details>
<summary>参数和体积</summary>

- 文件构成：`plugin.json`、`themes/*.json`（8 个预设）、`assets/*.webp`（12 张无损动图），纯配置与动图资源。
- 尺寸与渲染：`576x324`，`rendering: "pixelated"`。
- 动画循环：
  - `home-*.webp`：48 帧 @ 170ms（`8.16s`）
  - `chat-*.webp`：112 帧 @ 200ms（`22.4s`）
  - `chat-*-quiet-*.webp`：32 帧 @ 220ms（`7.04s`）
- 配色：`cardBorder` 为 `#00000000`，分隔线约 4%，无 `chatColumn` 竖框；正文与 18 个 Prism 语法色过了 WCAG AA+ 对比度校验。
- 体积：主页 `414.7 - 754.0 KiB`，摸头版 `1,148.2 - 2,351.7 KiB`，安静版 `306.6 - 680.7 KiB`。总计 `9.80 MiB`，运行时只加载当前预设那 2 张（官方上限单文件 `4 MiB`）。

</details>

## 致谢

完整署名在 [CREDITS.md](CREDITS.md)。

- 像素精灵：[yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan)（`CC BY-NC-SA 4.0`）
- 角色原创设计：ZipZipPipe（胖次狐，[Bilibili](https://space.bilibili.com/4168597)）
- 上游设定图：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)（`CC BY-NC-SA 4.0`）
- 管线与 CC0 白模：[cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- 灵感来源：[JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel)、[catppuccin/catppuccin](https://github.com/catppuccin/catppuccin)、[SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## 协议

跟着上游像素资产和设定图走，使用 **CC BY-NC-SA 4.0**，详见 [LICENSE](LICENSE)。
