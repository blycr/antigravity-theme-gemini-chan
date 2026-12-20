<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel Theme</h1>
  <p>Animated pixel-art Christmas and Winter UI theme plugin for Google Antigravity.</p>
  <p><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>
</div>

## Overview

`gemini-chan-pixel-theme` is a native Google Antigravity UI theme plugin (`plugin.json` + `themes/*.json` + `assets/*.webp`). It requires no `app.asar` patches, no injected scripts, and survives client updates cleanly.

Features:
- **8 paired presets (Dark & Light)** covering Christmas (`Gemini Noel`) and aurora/snow (`Gemini Winter`), each with an occasional-headpat version and a calm `Quiet` version.
- **Borderless pastel palettes**: transparent `cardBorder` (`#00000000`), soft ~4% dividers, no vertical `chatColumn` framing rails, and WCAG AA+ verified contrast across body copy, buttons, status tokens, and all 18 Prism syntax tokens.
- **Animated Home & Chat pages**: `576x324` lossless animated WebPs rendered with `rendering: "pixelated"` for razor-sharp nearest-neighbor pixels.
- **Dual-state responsive Chat slots**: short foreground props tuck completely behind the composer when shifting between Overview closed and Overview open without clipping.
- **Full-width rolling snowbank**: asymmetric slopes extending past the composer bottom hairline with clipped snow shadows, foreground snow collars, and bounce lighting.
- **Calm, low-fatigue headpat loop**: Gemini-chan watches your conversation quietly and turns to gently pat her companion once every `22.4s`.

## Presets

| Preset | Mode | Home Animation | Chat Animation |
| :--- | :--- | :--- | :--- |
| `Gemini Noel` | Dark / Light | `48f @ 170ms` (`8.16s`): Santa sleigh, garlands, moon/morning glow, strolling Gemini-chan with footprints | `112f @ 200ms` (`22.4s`): occasional headpat with calico kitten, fairy lights, gifts / candy cane |
| `Gemini Noel Quiet` | Dark / Light | Same as `Gemini Noel` | `32f @ 220ms` (`7.04s`): calm breathing, blinking, slow tail wag, no headpat |
| `Gemini Winter` | Dark / Light | `48f @ 170ms` (`8.16s`): pixel aurora / pastel clouds, star chimes, frozen pond, hopping bunny | `112f @ 200ms` (`22.4s`): occasional headpat with arctic fox, aurora / chimes, bunny / ice lantern |
| `Gemini Winter Quiet` | Dark / Light | Same as `Gemini Winter` | `32f @ 220ms` (`7.04s`): calm breathing, blinking, slow tail wag, no headpat |

## Screenshots

### Home Views (with host vertical fade mask simulation)
![Home preview](docs/home-preview.png)

### Chat Views (Overview closed vs Overview open)
![Chat preview](docs/chat-preview.png)

### Headpat Keyframe Sequence (3x pixel zoom)
![Headpat keyframes](docs/headpat-keyframes.png)

### Ground & Snow Contact Detail (3x pixel zoom)
![Ground contact detail](docs/ground-contact-detail.png)

## Installation

### Option 1: Clone into global Antigravity plugins directory

```bash
git clone https://github.com/blycr/gemini-chan-pixel-theme.git ~/.gemini/config/plugins/gemini-pixel-noel
```

On Windows PowerShell:

```powershell
git clone https://github.com/blycr/gemini-chan-pixel-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-pixel-noel"
```

### Option 2: Antigravity CLI

```bash
agy plugin install https://github.com/blycr/gemini-chan-pixel-theme
```

After installing, open **Settings > Appearance > Preset** (or the plugin card under **Customizations**) and apply any of the `Gemini Noel` / `Gemini Winter` presets. If the newly created folder is not yet visible in the desktop cache, refresh or restart the client.

## Native `/theme` Boundaries

Because this is an official sandboxed `/theme` plugin:
- Wallpapers run in browser secure `<img>` mode with no JavaScript or pointer events (no click-to-pet interaction or runtime frequency slider).
- The frosted greeting pill on the Home view is rendered by the host whenever `wallpapers.home` is set; this plugin positions the village below the pill and fills the upper sky band instead.
- Use the `Quiet` presets if you prefer zero headpat motion, or revert to `Default` anytime in **Settings > Appearance > Preset**.

## Asset Sizes

All WebP assets are `576x324` lossless animated WebPs well within Antigravity's `4 MiB` per-file limit:
- `home-*.webp`: `414.7 - 754.0 KiB` (48 frames)
- `chat-*.webp` (headpat): `1,148.2 - 2,351.7 KiB` (112 frames)
- `chat-*-quiet-*.webp`: `306.6 - 680.7 KiB` (32 frames)
- Total repository plugin payload: `9.80 MiB` (note: only the active preset's two WebP files load at runtime).

## Credits & Inspirations

See [CREDITS.md](CREDITS.md) for full attribution.

- Sprites: [yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan) (`CC BY-NC-SA 4.0`)
- Original character design: ZipZipPipe ([Bilibili](https://space.bilibili.com/4168597))
- Upstream character sheet: [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) (`CC BY-NC-SA 4.0`)
- Sprite workflow & CC0 mannequins: [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- Inspiration: [JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel), [catppuccin/catppuccin](https://github.com/catppuccin/catppuccin), [SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## License

Licensed under **CC BY-NC-SA 4.0** (Attribution-NonCommercial-ShareAlike) to comply with the upstream sprite and character-sheet licenses. See [LICENSE](LICENSE).
