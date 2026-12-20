<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel</h1>
  <p>给 Google Antigravity 用的像素风 Gemini 娘主题插件。<br/>圣诞和冬日两套雪景，明暗各一套，右下角还带了只小猫或小白狐。</p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
</div>

<p align="center">
  <img src="docs/chat-preview.png" alt="Gemini-chan Pixel 对话页预览" width="100%" />
</p>

<p align="center"><sub>对话页实景：左边收起 Overview，右边展开 Overview。</sub></p>

## 里面有什么

- 两套雪景，深色和浅色都有：圣诞（`Gemini Noel`，暖色灯串、驯鹿雪橇、小三花猫）和冬日（`Gemini Winter`，极光、雪地、小白狐）。
- 每隔 22 秒左右，Gemini 娘会走过去摸一下旁边的小猫或白狐，摸完站回原位。觉得晃眼就换 `Quiet` 版，只剩呼吸、眨眼和慢摇尾巴。
- 去掉了硬边框和竖线，粉彩底色，平时看字、写代码不刺眼。
- 照着真实窗口尺寸摆的位置：底下一整条雪坡把输入框下沿那条缝挡住了；开关右上角 Overview 时，礼物盒、拐杖糖、雪兔和冰灯会完整藏进或露出输入框旁边，不会切一半。
- 走官方主题插件机制，不改客户端文件，不想用了切回 `Default` 就行。

## 安装

### 方式一：直接让 Agent 装 **（推荐）**

这主题本来就是 AI 搓出来的，装也直接丢给它就行。发给 Antigravity 或你常用的 Agent；只要圣诞、冬日或 Quiet 版，顺手跟它说一句：

```text
帮我从 https://github.com/blycr/antigravity-theme-gemini-chan/releases/latest 装这个 Antigravity 主题插件（默认下 `full` 完整包，如果我指定了圣诞/冬日/Quiet/摸头就下对应的分包），解压到 ~/.gemini/config/plugins/gemini-pixel-noel。本机有 agy CLI 且要装完整包的话，也可以直接用 `agy plugin install https://github.com/blycr/antigravity-theme-gemini-chan`。确认目录干净、装好后告诉我怎么切预设。
```

### 方式二：去 [Releases](https://github.com/blycr/antigravity-theme-gemini-chan/releases/latest) 下压缩包

不用 git 也不用 CLI。选一个下下来，把里面的 `gemini-pixel-noel` 文件夹解压到 `~/.gemini/config/plugins/`（Windows：`%USERPROFILE%\.gemini\config\plugins\`）。所有包共用同一个目录名，换包直接覆盖，不会多出一堆重复卡片。

| 压缩包 | 包含预设（均为深浅成对） | 体积 |
| :--- | :--- | :---: |
| `gemini-chan-pixel-full-v4.0.0.zip` | 全部 8 套 **（推荐）** | `9.8 MiB` |
| `gemini-chan-pixel-noel-v4.0.0.zip` | 圣诞 4 套（`Noel` + `Noel Quiet`） | `4.3 MiB` |
| `gemini-chan-pixel-winter-v4.0.0.zip` | 冬日 4 套（`Winter` + `Winter Quiet`） | `5.5 MiB` |
| `gemini-chan-pixel-headpat-v4.0.0.zip` | 摸头 4 套（`Noel` + `Winter`） | `8.1 MiB` |
| `gemini-chan-pixel-quiet-v4.0.0.zip` | 安静 4 套（`Noel Quiet` + `Winter Quiet`） | `4.0 MiB` |

### 方式三：CLI 或手动克隆（完整包）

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

装完去 **Settings > Appearance > Preset**（或者 **Customizations** 面板里）选一套就行。没立刻刷出来的话，重启或刷新一下客户端。

## 预设

| 预设 | 深浅色 | 画面内容 |
| :--- | :--- | :--- |
| `Gemini Noel` | 都有 | 彩灯、雪橇、礼物盒与拐杖糖、小三花猫（约 22 秒摸一次头） |
| `Gemini Noel Quiet` | 都有 | 同款画面，不摸头 |
| `Gemini Winter` | 都有 | 极光、雪地、雪兔与冰灯、小白狐（约 22 秒摸一次头） |
| `Gemini Winter Quiet` | 都有 | 同款画面，不摸头 |

## 更多截图

**主页**（按客户端自带的上下渐隐遮罩模拟）：

![主页明暗双模式预览](docs/home-preview.png)

**摸头关键帧**（3 倍放大）：

![摸头关键帧](docs/headpat-keyframes.png)

**地面和雪面衔接**（3 倍放大）：

![地面与雪坡细节](docs/ground-contact-detail.png)

## 说明

- 客户端限制主题壁纸不能跑脚本，也没法响应鼠标，所以点不了摸头，也调不了频率。嫌动得多就换 `Quiet` 版。
- 只要设了主页壁纸，中间那条问候语胶囊就会一直留着，这是客户端自带的。所以把主景放天上，小镇放到胶囊下面。
- 想换回默认外观，在 **Settings > Appearance > Preset** 里选 `Default`。

<details>
<summary>参数和体积</summary>

- 文件构成：`plugin.json`、`themes/*.json`（8 个预设）、`assets/*.webp`（12 张无损动图）。不改 `app.asar`，不注入脚本。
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
