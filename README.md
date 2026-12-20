<div align="center">
  <img src="assets/logo.png" width="96" height="96" alt="Gemini-chan Pixel logo" />
  <h1>Gemini-chan Pixel</h1>
  <p>A cozy animated pixel-art companion for Google Antigravity.<br/>Christmas &amp; Winter scenes, soft Dark &amp; Light moods, and occasional gentle headpats.</p>
  <p><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>
  <p>8 Ready-to-Use Presets &middot; Dark &amp; Light &middot; Safe Native Plugin &middot; CC BY-NC-SA 4.0</p>
  <p><a href="#preview">Preview</a> &middot; <a href="#highlights">Highlights</a> &middot; <a href="#presets">Presets</a> &middot; <a href="#install">Install</a> &middot; <a href="#credits">Credits</a></p>
</div>

<p align="center">
  <img src="docs/chat-preview.png" alt="Gemini-chan Pixel chat preview showing Overview closed and open states" width="100%" />
</p>

<p align="center"><em>Open or close the Overview panel and tiny winter props tuck cleanly behind the input box.</em></p>

---

<h2 id="highlights">Why You Will Like It</h2>

| Highlight | What you get |
| :--- | :--- |
| **A tiny friend who keeps you company** | Gemini-chan hangs out in the corner with a calico kitten (Christmas) or an arctic fox (Winter). Every 20 seconds or so, she steps over for a gentle headpat and a quiet smile. |
| **Calm mode for deep focus** | Want zero distractions while reading or coding? Switch to a `Quiet` preset for soft breathing, blinking, and a slow tail wag without any headpats. |
| **Soft colors for day and night** | Clean, borderless pastel surfaces with no harsh boxes or glare, tuned so long chats and code stay comfortable to read in both Dark and Light modes. |
| **Built around your real layout** | The rolling snowbank seals neatly under the input box, and small props (gifts, candy cane, bunny, ice lantern) sit cleanly out of the way when panels open or close. |
| **Safe and effortless to remove** | Uses Antigravity's official theme plugin format. It never modifies app files, survives updates, and reverts to `Default` in two clicks. |

---

<h2 id="preview">Preview</h2>

### Home Screen
Starry skies, Santa's sleigh, pixel auroras, and a strolling Gemini-chan leaving footprints below the greeting bar.

<img src="docs/home-preview.png" alt="Gemini-chan Pixel home screen previews in dark and light modes" width="100%" />

### Gentle Headpat Moments (3x Zoom)
Rare enough to stay charming rather than distracting: she quietly watches the chat, turns over, smiles gently, and gives a soft pat.

<img src="docs/headpat-keyframes.png" alt="Close-up keyframes of the headpat animation" width="100%" />

### Snow &amp; Ground Details (3x Zoom)
Soft shadows, drifted snow collars, and gentle warm bounce light settle every tree, lantern, gift box, and paw into the snow.

<img src="docs/ground-contact-detail.png" alt="Close-up of ground contact shadows and snow collars" width="100%" />

---

<h2 id="presets">Choose Your Mood</h2>

| Preset | Modes | Vibe | Companion |
| :--- | :--- | :--- | :--- |
| `Gemini Noel` | Dark &amp; Light | Warm fairy lights, Santa sleigh, gifts &amp; candy cane | Calico kitten (occasional headpat) |
| `Gemini Noel Quiet` | Dark &amp; Light | Same cozy Christmas scene, extra calm | Calico kitten (breathing only) |
| `Gemini Winter` | Dark &amp; Light | Glowing aurora, falling snow, bunny &amp; ice lantern | Arctic fox (occasional headpat) |
| `Gemini Winter Quiet` | Dark &amp; Light | Same peaceful winter scene, extra calm | Arctic fox (breathing only) |

---

<h2 id="install">Install</h2>

### Option 1: Let Your Agent Install It **(Recommended)**

This project was built with AI, and in the AI era the easiest way to install it is simply asking your Agent. Copy and paste the prompt below into Antigravity (or your preferred coding agent):

```text
Please install the Antigravity theme plugin from https://github.com/blycr/gemini-chan-pixel-theme into my global plugins folder (~/.gemini/config/plugins/gemini-pixel-noel), or run `agy plugin install https://github.com/blycr/gemini-chan-pixel-theme` if the CLI is available. Keep the plugin folder clean (no extra dev files), confirm it is installed properly, and tell me how to switch presets.
```

### Option 2: Antigravity CLI

```bash
agy plugin install https://github.com/blycr/gemini-chan-pixel-theme
```

### Option 3: Manual Clone

macOS / Linux:

```bash
git clone https://github.com/blycr/gemini-chan-pixel-theme.git ~/.gemini/config/plugins/gemini-pixel-noel
```

Windows PowerShell:

```powershell
git clone https://github.com/blycr/gemini-chan-pixel-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-pixel-noel"
```

### Apply the Theme

Open **Settings > Appearance > Preset** (or the plugin card under **Customizations**) and pick any `Gemini Noel` or `Gemini Winter` preset. If it does not appear immediately after installation, refresh or restart Antigravity once.

---

## Good to Know

- **Can I click to pet her or adjust the pat speed?** Antigravity's native themes only support looping background images without scripts or click events. If you want a stiller screen, switch to one of the `Quiet` presets.
- **Why is the Home greeting bar still there?** Antigravity always shows that frosted pill whenever a Home wallpaper is set, so the scene fills the sky above it and places the village neatly below.
- **How do I go back to the original look?** Open **Settings > Appearance > Preset** and select `Default` anytime.

<details>
<summary><strong>Technical Specs (for developers &amp; curious minds)</strong></summary>

- **Native plugin structure**: `plugin.json` + 8 preset files in `themes/*.json` + 12 animated assets in `assets/*.webp`. No `app.asar` patches and no injected JavaScript.
- **Crisp pixel rendering**: `576x324` lossless animated WebPs displayed with `rendering: "pixelated"` (nearest-neighbor scaling) so sprites stay sharp at any window size.
- **Animation loops**:
  - Home (`home-*.webp`): `48` frames at `170ms` (`8.16s`)
  - Chat with headpat (`chat-*.webp`): `112` frames at `200ms` (`22.4s`)
  - Chat Quiet (`chat-*-quiet-*.webp`): `32` frames at `220ms` (`7.04s`)
- **Palette &amp; readability**: transparent `cardBorder` (`#00000000`), ~4% soft dividers, no vertical `chatColumn` framing rails, and WCAG AA+ verified contrast across UI text, controls, status badges, and all 18 Prism syntax tokens.
- **Asset footprint**: well within Antigravity's `4 MiB` per-file limit (`home-*.webp`: `414.7 - 754.0 KiB`, `chat-*.webp`: `1,148.2 - 2,351.7 KiB`, `chat-*-quiet-*.webp`: `306.6 - 680.7 KiB`; `9.80 MiB` total on disk, only 2 WebPs loaded per active preset).

</details>

---

<h2 id="credits">Credits &amp; Inspiration</h2>

Full attribution details live in [CREDITS.md](CREDITS.md).

- Pixel sprites: [yiqiangchen2026/pixel-ai-chan](https://github.com/yiqiangchen2026/pixel-ai-chan) (`CC BY-NC-SA 4.0`)
- Original character design: ZipZipPipe ([Bilibili](https://space.bilibili.com/4168597))
- Upstream character sheet: [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) (`CC BY-NC-SA 4.0`)
- Sprite workflow &amp; CC0 mannequins: [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
- Inspiration: [JsonLee12138/jolio-noel](https://github.com/JsonLee12138/jolio-noel), [catppuccin/catppuccin](https://github.com/catppuccin/catppuccin), [SleepyCatHey/CozyPixels](https://github.com/SleepyCatHey/CozyPixels)

## License

Released under **CC BY-NC-SA 4.0** (Attribution-NonCommercial-ShareAlike) to match the upstream sprite and character-sheet licenses. See [LICENSE](LICENSE).
