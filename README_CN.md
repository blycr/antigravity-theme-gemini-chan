<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel</h1>
  <p>给 Google Antigravity 换上一位会动的像素小伙伴。<br/>圣诞与极光冬日双景、柔和明暗双模式，偶尔还会转身摸摸小动物。</p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
  <p>8 套开箱预设 &middot; 明暗双模式 &middot; 原生安全插件 &middot; CC BY-NC-SA 4.0</p>
  <p><a href="#预览效果">预览效果</a> &middot; <a href="#亮点特性">亮点特性</a> &middot; <a href="#预设风格">预设风格</a> &middot; <a href="#安装方式">安装方式</a> &middot; <a href="#致谢与协议">致谢与协议</a></p>
</div>

<p align="center">
  <img src="docs/chat-preview.png" alt="Gemini-chan Pixel 对话页预览（Overview 关闭与开启对比）" width="100%" />
</p>

<p align="center"><em>开关右上角 Overview 面板时，礼物盒、拐杖糖、雪兔与冰灯会恰好藏入或亮出输入框两侧，不露半截。</em></p>

---

<h2 id="亮点特性">为什么你会喜欢它</h2>

| 亮点 | 实际体验 |
| :--- | :--- |
| **角落里有只陪你干活的小伙伴** | 圣诞场景陪着小三花猫，冬日场景陪着小白狐。平时安静呼吸陪伴，每隔二十多秒才会轻迈两步、眯眼微笑摸摸头。 |
| **想专心时随时切安静版** | 觉得动态摸头偶尔分心？每组主题都备有 `Quiet` 安静预设，只保留轻轻呼吸、眨眼和慢摇尾巴，零打扰。 |
| **白天夜晚都耐看** | 去掉了多余的硬边框和竖线，用柔和的粉彩底色搭出干净呼吸感，写代码、读长文长时间盯着也不刺眼。 |
| **贴合真实窗口比例** | 贯穿底部的起伏雪坡严实托住输入框，小物件在侧栏开合之间自然隐藏或出现，告别尴尬裁切和露白边。 |
| **安全无侵入，随时还原** | 纯官方主题插件，不改客户端文件、不怕更新失效，想换回默认外观只需两步点击。 |

---

<h2 id="预览效果">预览效果</h2>

### 主页风景
上方铺满圣诞雪橇、彩灯花环、波动极光与星铃冰棱，Gemini 娘在下方雪地里漫步并留下小小脚印。

<img src="docs/home-preview.png" alt="Gemini-chan Pixel 主页明暗双模式预览" width="100%" />

### 摸头瞬间特写（3x 放大）
频率克制不腻眼：安静看屏幕 -> 转身靠近 -> 温柔眯眼笑与轻摸头顶 -> 飘出小小爱心。

<img src="docs/headpat-keyframes.png" alt="摸头动画关键帧 3 倍放大细节" width="100%" />

### 雪坡与接地细节（3x 放大）
冷调柔和投影、前景积雪包裹领圈与暖光漫反射，让圣诞树、冰灯、礼物盒和小爪子都稳稳落在雪里。

<img src="docs/ground-contact-detail.png" alt="地面雪坡与物件接触细节 3 倍放大" width="100%" />

---

<h2 id="预设风格">选择你的氛围</h2>

| 预设名称 | 模式 | 画面氛围 | 陪伴搭档 |
| :--- | :--- | :--- | :--- |
| `Gemini Noel` | 深色 / 浅色 | 暖色圣诞彩灯、驯鹿雪橇、礼物盒与拐杖糖 | 小三花猫（偶尔摸头） |
| `Gemini Noel Quiet` | 深色 / 浅色 | 同款圣诞暖景，更沉静柔和 | 小三花猫（纯安静陪伴） |
| `Gemini Winter` | 深色 / 浅色 | 波动极光、飘雪、雪兔与冰灯 | 小白狐（偶尔摸头） |
| `Gemini Winter Quiet` | 深色 / 浅色 | 同款冬日极光景，更沉静柔和 | 小白狐（纯安静陪伴） |

---

<h2 id="安装方式">安装方式</h2>

### 方式一：让你的 Agent 帮你安装 **（推荐）**

现在已经是 AI 时代，而且这个主题本身也是 AI 的产物。你不需要记命令，直接把下面这段话发给 Antigravity（或你常用的 AI 编程助手）就行：

```text
请帮我安装 Antigravity 主题插件 https://github.com/blycr/gemini-chan-pixel-theme 到全局插件目录（~/.gemini/config/plugins/gemini-pixel-noel）；如果本机有 agy CLI，也可以直接用 `agy plugin install https://github.com/blycr/gemini-chan-pixel-theme`。请保持插件目录干净（不要留多余开发文件），确认安装完成后告诉我怎么切换预设。
```

### 方式二：一行 CLI 命令

```bash
agy plugin install https://github.com/blycr/gemini-chan-pixel-theme
```

### 方式三：手动克隆

macOS / Linux：

```bash
git clone https://github.com/blycr/gemini-chan-pixel-theme.git ~/.gemini/config/plugins/gemini-pixel-noel
```

Windows PowerShell：

```powershell
git clone https://github.com/blycr/gemini-chan-pixel-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-pixel-noel"
```

### 启用主题

打开 **Settings > Appearance > Preset**（或在 **Customizations** 面板找到对应卡片），选择任意 `Gemini Noel` 或 `Gemini Winter` 预设即可。若刚安装完暂时没刷出来，刷新或重启一次客户端即可看到。

---

## 常见问题

- **能用鼠标点击摸头，或者自己调摸头频率吗？** 官方主题壁纸仅支持纯循环动画，不能运行脚本或响应点击。如果觉得摸头太频繁，可以随时切到 `Quiet` 安静版预设。
- **为什么主页中间的问候语胶囊还在？** 只要设置了主页壁纸，Antigravity 客户端就会固定显示这个问候语胶囊，所以我们把主景铺在上方天空，小镇安静放在胶囊下方。
- **想恢复原来的界面怎么办？** 在 **Settings > Appearance > Preset** 里切回 `Default` 即可。

<details>
<summary><strong>技术规格（给开发者与好奇的朋友）</strong></summary>

- **原生结构**：`plugin.json` + 8 个 `themes/*.json` 预设 + 12 张 `assets/*.webp` 动图，无 `app.asar` 修改，无注入脚本。
- **像素渲染**：`576x324` 无损动态 WebP，使用 `rendering: "pixelated"` 邻近插值缩放，保持逐像素锐利不发糊。
- **循环时长**：
  - 主页（`home-*.webp`）：`48` 帧 @ `170ms`（`8.16s`）
  - 对话页摸头版（`chat-*.webp`）：`112` 帧 @ `200ms`（`22.4s`）
  - 对话页安静版（`chat-*-quiet-*.webp`）：`32` 帧 @ `220ms`（`7.04s`）
- **配色与可读性**：`cardBorder` 全透明（`#00000000`），约 4% 弱分隔线，无 `chatColumn` 竖框；正文、控件、状态色与 18 个 Prism 语法色均通过 WCAG AA+ 对比度校验。
- **文件体积**：全部远低于官方单文件 `4 MiB` 上限（主页 `414.7 - 754.0 KiB`，摸头版 `1,148.2 - 2,351.7 KiB`，安静版 `306.6 - 680.7 KiB`；总资源 `9.80 MiB`，运行时仅加载当前预设对应的 2 张壁纸）。

</details>

---

<h2 id="致谢与协议">素材致谢与灵感来源</h2>

完整署名见 [CREDITS.md](CREDITS.md)。

- 像素精灵素材：[yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan)（`CC BY-NC-SA 4.0`）
- 角色原创设计：ZipZipPipe（胖次狐，[Bilibili](https://space.bilibili.com/4168597)）
- 上游设定图来源：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)（`CC BY-NC-SA 4.0`）
- 像素管线与 CC0 白模参考：[cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- 风格与架构灵感：[JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel)、[catppuccin/catppuccin](https://github.com/catppuccin/catppuccin)、[SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## 开源协议

为遵循上游像素资产与设定图协议，本仓库采用 **CC BY-NC-SA 4.0**（署名 - 非商业性使用 - 相同方式共享）发布，详见 [LICENSE](LICENSE)。
