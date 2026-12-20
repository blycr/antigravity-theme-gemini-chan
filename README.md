<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel</h1>
  <p>Lightweight pixel-art Gemini-chan theme plugin for Google Antigravity.<br/>Christmas and winter scenes, dark and light, with a kitten or arctic fox in the corner.</p>
  <p><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>
</div>

<p align="center">
  <img src="docs/chat-preview.png" alt="Gemini-chan Pixel chat view with Overview closed and open" width="100%" />
</p>

<p align="center"><sub>Chat view: Overview closed (left) and open (right).</sub></p>

## What's in it

- Two scenes, each in dark and light: Christmas (`Gemini Noel`, lights, sleigh, calico kitten) and winter (`Gemini Winter`, aurora, snow, arctic fox).
- Every ~22 seconds, Gemini-chan walks over and pats the kitten or fox, then stands back. If that gets distracting, switch to the `Quiet` preset -- she just breathes, blinks, and wags her tail.
- Soft borderless pastel colors tuned for comfortable reading and coding.
- Fitted to the real Antigravity window: the snowbank covers the gap under the input box, and the small props (gifts, candy cane, bunny, ice lantern) sit cleanly in or behind the input box as you toggle Overview.
- Lightweight native theme plugin: only the active preset's 2 animated WebPs load at runtime. Switch back to `Default` anytime.

## Install

Paste this into Antigravity (or any coding agent), then pick a preset under **Settings > Appearance > Preset**:

```text
Install the Antigravity theme plugin from https://github.com/blycr/antigravity-theme-gemini-chan into ~/.gemini/config/plugins/gemini-pixel-noel (grab the `full` zip from Releases by default, or the matching pack if I specify Noel, Winter, Headpat, or Quiet).
```

<details>
<summary>Manual install (Release zips / CLI / git)</summary>

### Download from [Releases](https://github.com/blycr/antigravity-theme-gemini-chan/releases/latest)

Extract the `gemini-pixel-noel` folder inside your chosen zip to `~/.gemini/config/plugins/` (Windows: `%USERPROFILE%\.gemini\config\plugins\`). All packs share the same folder name, so swapping packs cleanly replaces the previous one.

| Package | Included (Dark & Light pairs) | Size |
| :--- | :--- | :---: |
| `gemini-chan-pixel-full-v4.0.0.zip` | All 8 presets **(Recommended)** | `9.8 MiB` |
| `gemini-chan-pixel-noel-v4.0.0.zip` | Christmas 4 (`Noel` + `Noel Quiet`) | `4.3 MiB` |
| `gemini-chan-pixel-winter-v4.0.0.zip` | Winter 4 (`Winter` + `Winter Quiet`) | `5.5 MiB` |
| `gemini-chan-pixel-headpat-v4.0.0.zip` | Headpat 4 (`Noel` + `Winter`) | `8.1 MiB` |
| `gemini-chan-pixel-quiet-v4.0.0.zip` | Calm 4 (`Noel Quiet` + `Winter Quiet`) | `4.0 MiB` |

### CLI or git clone (full pack)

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

Refresh or restart Antigravity once if the plugin takes a moment to appear.

</details>

## Presets

| Preset | Dark / Light | What's on screen |
| :--- | :--- | :--- |
| `Gemini Noel` | Both | Lights, sleigh, gifts & candy cane, calico kitten (headpat every ~22s) |
| `Gemini Noel Quiet` | Both | Same scene, idle breathing only |
| `Gemini Winter` | Both | Aurora, snow, bunny & ice lantern, arctic fox (headpat every ~22s) |
| `Gemini Winter Quiet` | Both | Same scene, idle breathing only |

## More screenshots

**Home screen** (with Antigravity's vertical fade mask applied):

![Home previews in dark and light](docs/home-preview.png)

**Headpat frames** (3x zoom):

![Headpat animation keyframes](docs/headpat-keyframes.png)

**Ground contact** (3x zoom):

![Snowbank and ground contact details](docs/ground-contact-detail.png)

## Notes

- Theme wallpapers play looping images only (Antigravity keeps scripts and click events off here), so pick a `Quiet` preset whenever you prefer a calmer screen.
- The centered greeting pill on the Home page is drawn by Antigravity whenever a Home wallpaper is set. The sky fills the top half and the village sits underneath it.
- To revert, set **Settings > Appearance > Preset** back to `Default`.

<details>
<summary>Specs &amp; file sizes</summary>

- Files: `plugin.json`, 8 presets under `themes/*.json`, 12 lossless animated WebPs under `assets/*.webp`. Pure JSON config and image assets.
- Canvas: `576x324` with `rendering: "pixelated"`.
- Loops:
  - `home-*.webp`: 48 frames @ 170ms (`8.16s`)
  - `chat-*.webp`: 112 frames @ 200ms (`22.4s`)
  - `chat-*-quiet-*.webp`: 32 frames @ 220ms (`7.04s`)
- Palette: transparent `cardBorder` (`#00000000`), ~4% dividers, no `chatColumn` rails; checked WCAG AA+ contrast across UI text and 18 Prism syntax tokens.
- Sizes: `414.7 - 754.0 KiB` (home), `1,148.2 - 2,351.7 KiB` (chat), `306.6 - 680.7 KiB` (quiet). `9.80 MiB` total on disk; only the active preset's 2 WebPs load at runtime (Antigravity limit is `4 MiB` per file).

</details>

## Credits

See [CREDITS.md](CREDITS.md) for the full list.

- Sprites: [yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan) (`CC BY-NC-SA 4.0`)
- Character design: ZipZipPipe ([Bilibili](https://space.bilibili.com/4168597))
- Character sheet: [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) (`CC BY-NC-SA 4.0`)
- Sprite pipeline & CC0 mannequins: [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- Inspiration: [JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel), [catppuccin/catppuccin](https://github.com/catppuccin/catppuccin), [SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## License

**CC BY-NC-SA 4.0** (to match the upstream sprites and character sheet). See [LICENSE](LICENSE).
