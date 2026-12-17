---
name: kaitodeus-tiktok-production
description: End-to-end production workflow for @kaitodeus .NET TikTok tutorials: concise 11–12 slide outline & caption planning, 9:16 dark neon cover generation, 9:16 (1080x1920) light-mode self-study HTML slides with direct instructional text, ①→②→③ reading flow, and desktop IDE/Terminal/SSMS/Swagger mockups exported via headless Chrome, plus optional video assembly.
---

# KaitoDeus TikTok `.NET` Photo Carousel & Tutorial Production Skill

Use this workflow when creating a new Topic (Topic 24+) for `@kaitodeus` or any similar Vietnamese programming tutorial series.

---

## 1. Pre-Production: Context & Self-Study Outline Review
1. Read `context.md` (channel style, format history) and `roadmap.md` (next planned topic).
2. Draft a **concise, high-density slide-by-slide outline** (**~11–12 slides** total: Slide 1 Cover + Slides 2..N) designed for **silent self-reading on mobile** (no voiceover needed):
   - Every slide follows a clear top-to-bottom reading flow (`① → ② → ③`) combining direct Vietnamese guidance text, code/diagrams, and a 1-line key takeaway.
   - Include **desktop programming mockups** (IDE, Solution Explorer, NuGet UI, Terminal/CLI output, SSMS, Swagger UI) so beginners see real-world context.
3. Draft the concise TikTok Photo Slideshow caption (`caption.txt`) alongside the outline for user review before generating final assets.

---

## 2. Visual Production

### A. Slide 1 Cover (`9:16` Dark Cyberpunk/Neon)
- Generate via `image-generator` subagent matching `context.md` Section 2:
  - Background: `#050714`–`#0B0F26` with subtle circuit/grid accents.
  - Palette: Electric cyan (`#00E5FF`), neon blue (`#2979FF`), violet/purple (`#9D4EDD` / `#7B2CBF`).
  - Top-left pill: `TOPIC <N>` · Top-right glowing hexagon: `.NET Core`.
  - Centerpiece: 3-node architecture diagram + colored method/feature pills + bottom tagline `HỌC ĐÚNG • LÀM CHẮC • ĐI XA CÙNG .NET`.
- Save as `topic-<N>/slide-01-cover.jpg` and verify with `read_file`.

### B. Content Slides 2..N (`9:16` Mobile Light-Mode HTML → `1080x1920` PNG)
- **Do NOT use AI image/video generation for code-heavy or UI mockup slides** (prone to code typos and API quota limits).
- Run `modern-web-guidance` first when updating CSS/layout primitives (`form-factor-adaptation`, `responsive-table`).
- Build `topic-<N>/slides.html` as a **`720x1280` CSS `9:16` mobile canvas** in clean light-mode NotebookLM aesthetic (`#F7F8FA` canvas, `#FFFFFF` cards, `#0F172A` headings, `#2563EB` / `#7C3AED` accents, `Inter` + `JetBrains Mono` fonts):
  - **Minimal Chrome:** Keep only the top-right `02 / <total>` pill badge (no top-left topic tag, no bottom footer bar).
  - **Full-Frame Mobile Balance:** Apply `padding: 52px 54px 116px 40px` on `.slide` (and `.slide.visible` in `body.export-mode`) with `justify-content: space-between` across `.slide-body` and large mobile typography (`h1: 37px`, body `16–17.5px`, code `13.4–14.6px`) so content naturally fills ~85–88% of the `1080x1920` vertical frame without empty bottom voids or stretched dark code boxes.
  - **Direct Self-Study Flow:** Structure each slide vertically with numbered badges (`①`, `②`, `③`), `↓` flow connector pills, aligned `.code-rows` / `.cl` gutter badges linked to explanation rows, `font-variant-ligatures: none` on `pre` and `code.inline`, and `text-wrap: balance` / `pretty`.
  - **Export Support:** Include `?export=<slideNum>` query parameter (`body.export-mode`) to hide the toolbar and render full-bleed `100vw x 100vh`.
- Export each slide to `1080x1920` PNG using headless Chrome with an isolated `--user-data-dir`:
  ```powershell
  $chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
  $tmpProfile = Join-Path $env:TEMP "chrome_headless_export"
  $urlBase = "file:///d:/.kaitodeus-tiktok/topic-<N>/slides.html"
  foreach ($n in 2..$totalSlides) {
    $padded = "{0:D2}" -f $n
    $out = "d:\.kaitodeus-tiktok\topic-<N>\slide-$padded.png"
    Start-Process -FilePath $chrome -ArgumentList "--headless=new","--disable-gpu","--user-data-dir=`"$tmpProfile`"","--window-size=720,1280","--force-device-scale-factor=1.5","--hide-scrollbars","--screenshot=`"$out`"","`"$urlBase`?export=$n`"" -Wait | Out-Null
  }
  ```
- Verify `1080x1920` resolution, safe-zone pixel margins, and visually inspect exported PNGs (delegate bulk >3 image QA audits to a `research` subagent) to ensure zero line-clipping, awkward wrapping, or syntax errors.

### C. Optional AI Video Intro / Cover Animation & B-Roll (`ai-video-generation`)
- **Only when requested:** Keep HTML/Chrome PNG slides for all code and technical UI mockups. Use `ai-video-generation`, `image-to-video`, and `video-prompting-guide` (`belt` CLI via `inference.sh`) only for short **2–5s** hook intros, transitional B-roll, or subtle Image-to-Video animation of `slide-01-cover.jpg`.
- **Subtle Motion Only:** Prefer subtle camera/atmosphere motion (e.g., slow dolly/push-in, pulsing neon glow, subtle particles via `alibaba/wan-2-7-i2v` or `bytedance/seedance-2-5`) so Slide 1 typography stays readable without distortion.
- **Prerequisite:** Requires `belt` CLI (`irm https://cli.inference.sh/install.ps1 | iex` + `belt login`) before executing `belt app run ...` commands.

---

## 3. Copywriting & TikTok Photo Carousel Caption
1. If hooks are requested, provide 20 hooks (<15 words each) across 5 psychological angles: *Sợ bỏ lỡ, Tạo sự tò mò, Nâng vị thế, Phá vỡ kỳ vọng, Đánh thẳng vấn đề*.
2. Save `topic-<N>/caption.txt` for TikTok Photo Mode:
   - Short 1–2 line hook matching Slide 1.
   - Compact slide-by-slide quick map (`Slide 02–04`, `Slide 05`, ...) so viewers know what they'll learn by swiping.
   - Clear CTA (`Lưu lại để tra cứu & Follow @kaitodeus`) + targeted `.NET` hashtags.
   - *(Do not generate `tts-script.txt` unless the user explicitly asks for a narrated MP4 video.)*

---

## 4. Optional Video Assembly (Only When Narrated or Silent MP4 Is Explicitly Requested)
If the user explicitly requests an MP4 video version instead of (or alongside) the Photo Carousel:
1. **Resolve `ffmpeg.exe` dynamically:**
   ```powershell
   $ffmpeg = (Get-ChildItem "C:\Users\kenka\AppData\Local\CapCut\Apps" -Recurse -Filter "ffmpeg.exe" | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
   ```
2. **If narrated `.mp3` is provided (`1.25x` default):**
   - Speed up audio via `-filter:a "atempo=1.25" -c:a aac -b:a 192k` → temporary `.m4a`.
   - Extract inter-paragraph pause midpoints on the `1.0x` `.mp3` (`silencedetect=noise=-35dB:d=0.25`) and divide by `1.25` (`t_125x = m_1x / 1.25`).
3. **Render `1080x1920` (or `1920x1080`) 30fps video via `h264_mf` pipe:**
   - Pipe raw `bgr24` frames from Python (`cv2` + `PIL`) directly into `ffmpeg -c:v h264_mf -b:v 2200k -pix_fmt yuv420p -c:a copy -movflags +faststart -shortest` (matching the chosen aspect ratio `1080x1920` for `9:16` slides), verify the `.mp4`, and delete temp audio files.
