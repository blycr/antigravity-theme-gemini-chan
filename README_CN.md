<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel Theme</h1>
  <p>面向 Google Antigravity 的像素风 Gemini 娘圣诞与冬日动态主题插件。</p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
</div>

## 简介

`gemini-chan-pixel-theme` 是遵循官方规范的原生 Google Antigravity 主题插件（`plugin.json` + `themes/*.json` + `assets/*.webp`），无需修改 `app.asar`、不注入脚本，客户端更新后依然安全可用。

核心特性：
- **8 套明暗成对预设**：覆盖圣诞（`Gemini Noel`）与极光冬日（`Gemini Winter`），每组同时提供「偶尔摸头版」和纯安静陪伴的 `Quiet` 版。
- **无边框粉彩配色**：`cardBorder` 全透明（`#00000000`），弱化分隔线至 ~4%，无 `chatColumn` 竖框；全部正文、按钮、状态色与 18 个 Prism 语法色均通过 WCAG AA+ 对比度校验。
- **主页与对话页双端动画**：`576x324` 无损动态 `.webp`，启用 `rendering: "pixelated"` 保持逐像素锐利不发糊。
- **双状态响应槽位**：针对右上角 `Overview` 开/关引起输入框左右平移，在左右对称的隐藏槽位放置低矮小物件（圣诞礼物盒 / 拐杖糖、雪兔 / 冰灯），切换时完整藏入或亮出，不被裁切。
- **贯穿全宽的自然起伏雪坡**：雪线覆盖至实机输入框底沿之上，所有物体使用严格裁剪在雪面内的冷调接触阴影、前景积雪包裹领圈及局部彩光漫反射。
- **克制的摸头互动循环**：平时安静呼吸陪伴，每 `22.4` 秒才会转身轻迈两步、温柔摸头一次，避免视觉疲劳。

## 预设一览

| 预设名称 | 模式 | 主页动画（Home） | 对话页动画（Chat） |
| :--- | :--- | :--- | :--- |
| `Gemini Noel` | Dark / Light | `48f @ 170ms`（`8.16s`）：圣诞雪橇与驯鹿、花环彩灯、月牙/晨光、Gemini 娘雪地漫步留脚印 | `112f @ 200ms`（`22.4s`）：偶尔转身摸头小三花猫，含礼物盒/拐杖糖双槽位 |
| `Gemini Noel Quiet` | Dark / Light | 同 `Gemini Noel` | `32f @ 220ms`（`7.04s`）：纯安静呼吸、轻眨眼、慢摇尾巴，无摸头动作 |
| `Gemini Winter` | Dark / Light | `48f @ 170ms`（`8.16s`）：波动像素极光/粉白飘云、星铃冰棱、冰湖倒影、小兔轻跳 | `112f @ 200ms`（`22.4s`）：偶尔转身摸头小白狐，含雪兔/冰灯双槽位 |
| `Gemini Winter Quiet` | Dark / Light | 同 `Gemini Winter` | `32f @ 220ms`（`7.04s`）：纯安静呼吸、轻眨眼、慢摇尾巴，无摸头动作 |

## 预览截图

### 主页效果（含宿主纵向渐变遮罩模拟）
![主页预览](docs/home-preview.png)

### 对话页双状态效果（Overview 关闭 / 开启对比）
![对话页预览](docs/chat-preview.png)

### 摸头动画关键帧（3x 像素放大）
![摸头关键帧](docs/headpat-keyframes.png)

### 地面雪坡与物件接触细节（3x 像素放大）
![接地细节](docs/ground-contact-detail.png)

## 安装方法

### 方式一：克隆到全局插件目录

macOS / Linux:

```bash
git clone https://github.com/blycr/gemini-chan-pixel-theme.git ~/.gemini/config/plugins/gemini-pixel-noel
```

Windows PowerShell:

```powershell
git clone https://github.com/blycr/gemini-chan-pixel-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-pixel-noel"
```

### 方式二：通过 Antigravity CLI 安装

```bash
agy plugin install https://github.com/blycr/gemini-chan-pixel-theme
```

安装完成后，在 **Settings > Appearance > Preset**（或 **Customizations** 面板对应卡片）点击应用任意 `Gemini Noel` / `Gemini Winter` 预设即可。如桌面缓存尚未刷出新目录，刷新或重启一次客户端即可。

## 原生 `/theme` 边界说明

- 壁纸以浏览器安全 `<img>` 模式渲染，不支持 JS 与鼠标事件，因此无法点击触发摸头或提供运行时频率滑块。
- 只要配置了 `wallpapers.home`，宿主会自动显示居中的毛玻璃问候语胶囊；本插件采用「上方天空铺满主景 + 下方小镇避开胶囊」的布局方案。
- 不想要摸头动作时可直接切换到 `Quiet` 系列预设，或随时在 **Settings > Appearance > Preset** 恢复 `Default`。

## 资源体积

全部动态壁纸均为 `576x324` 无损 `.webp`，远低于官方单文件 `4 MiB` 上限（运行时仅加载当前启用预设的 2 张文件）：
- `home-*.webp`：`414.7 - 754.0 KiB`（48 帧）
- `chat-*.webp`（摸头版）：`1,148.2 - 2,351.7 KiB`（112 帧）
- `chat-*-quiet-*.webp`（安静版）：`306.6 - 680.7 KiB`（32 帧）
- 插件总资源体积：`9.80 MiB`

## 素材致谢与灵感来源

完整署名见 [CREDITS.md](CREDITS.md)。

- 像素精灵素材：[yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan)（`CC BY-NC-SA 4.0`）
- 角色原创设计：ZipZipPipe（胖次狐，[Bilibili](https://space.bilibili.com/4168597)）
- 上游设定图来源：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)（`CC BY-NC-SA 4.0`）
- 像素管线与 CC0 白模参考：[cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- 风格与架构灵感：[JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel)、[catppuccin/catppuccin](https://github.com/catppuccin/catppuccin)、[SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## 开源协议

为遵循上游像素资产与设定图协议，本仓库采用 **CC BY-NC-SA 4.0**（署名 - 非商业性使用 - 相同方式共享）发布，详见 [LICENSE](LICENSE)。
