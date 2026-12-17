# KaitoDeus TikTok Workspace Memory (`@kaitodeus`)

## Project References
- **Channel Style & History (Topic 1–20):** `context.md`
- **Production Workflow Skill:** `.agents/skills/kaitodeus-tiktok-production/SKILL.md` (and global `~/.gemini/config/skills/kaitodeus-tiktok-production/SKILL.md`)
- **AI Video Skills (`magentosh/superpowers`, Optional):**
  - `ai-video-generation`: `.agents/skills/ai-video-generation/SKILL.md` (synced to `~/.agents/skills/` and `~/.gemini/config/skills/`)
  - `image-to-video`: `.agents/skills/image-to-video/SKILL.md` (synced to `~/.agents/skills/` and `~/.gemini/config/skills/`)
  - `video-prompting-guide`: `.agents/skills/video-prompting-guide/SKILL.md` (synced to `~/.agents/skills/` and `~/.gemini/config/skills/`)

## Standard Production Rules (Topics 24+ — `9:16` Self-Study Photo Carousel Default)
> *(Topics 21–23 used `16:9` narrated MP4 videos; starting from Topic 24, the standard workflow outputs silent, swipeable `9:16` image slides with direct instructional text and clear reading flow.)*

1. **Review First:** Always present a condensed **~11–12 slide outline** (showing each slide's `① → ② → ③` reading flow) and concise TikTok `caption.txt` for approval before generating final media. Skip `tts-script.txt` and `.mp3` voiceover by default.
2. **Slide 1 Cover:** `9:16` dark cyberpunk/neon (`#050714`–`#0B0F26`), generated via `image-generator` subagent (`slide-01-cover.jpg`).
3. **Slides 2..N (`9:16` Light-Mode Self-Study Slides — `1080x1920`):**
   - Build in HTML/CSS (`slides.html`) using a `720x1280` CSS mobile canvas with clean NotebookLM light-mode styling (`#F7F8FA` canvas, `#FFFFFF` cards, `#0F172A` headings, `#2563EB` / `#7C3AED` accents, `Inter` + `JetBrains Mono` fonts).
   - **Self-Contained Reading Flow (No Voiceover Needed):** Every slide must be fast to scan, concise, and complete on its own:
     - Top-to-bottom visual flow using numbered step badges (`①`, `②`, `③`) and directional `↓` transition pills.
     - Aligned code-gutter markers (`.code-rows` / `.cl` rows) tied directly to numbered explanations below, with `font-variant-ligatures: none` on `pre` and `code.inline` so operators (`=>`, `->`, `!=`) stay literal.
     - Realistic desktop programming mockups (IDE, Solution Explorer, Terminal, SSMS, Swagger UI). Never use AI image/video generators to render code snippets or UI mockups.
   - **Full-Frame Mobile Balance & Minimal Chrome:** Keep only the top-right `02 / N` pill (no top-left topic labels or bottom footer bars), enforce balanced full-frame mobile padding (`padding: 52px 54px 116px 40px` CSS ≈ `78px` top, `81px` right, `174px` bottom, `60px` left in `1080x1920` px), use `justify-content: space-between` across `.slide-body` with large readable typography (`h1: 37px`, body `16–17.5px`, code `13.4–14.6px`), and fill ~85–88% of the vertical frame naturally without empty bottom voids or stretched empty code boxes.
   - **Export & QA:** Export to `1080x1920` PNG via headless Chrome (`--window-size=720,1280 --force-device-scale-factor=1.5 --hide-scrollbars` with isolated `--user-data-dir`), verify margin clearance, and visually audit every slide.
4. **Caption (`caption.txt`):** Concise TikTok Photo Slideshow caption containing a 1-line hook, slide-by-slide quick roadmap (`Slide 02–04`, ...), CTA (`Lưu lại & Follow @kaitodeus`), and hashtags.
5. **Optional Video / AI Video B-Roll (Only When Explicitly Requested):**
   - If the user asks for an animated cover, B-roll clip, or MP4 video version, load `ai-video-generation`, `image-to-video`, and `video-prompting-guide` (`belt` CLI, **Subtle > Dramatic** motion on `slide-01-cover.jpg`) and assemble via `ffmpeg` (`1.25x` voiceover + `silencedetect` + `h264_mf` pipe) or silent BGM slideshow as requested.
6. **Local Machine Tooling:**
   - **Chrome:** `C:\Program Files\Google\Chrome\Application\chrome.exe` (primary `1080x1920` slide PNG exporter).
   - **Python 3.13.5** (`PIL`, `cv2`) for image margin/QA validation and optional video frame rendering.
   - **FFmpeg:** Under `C:\Users\kenka\AppData\Local\CapCut\Apps\*\ffmpeg.exe` (supports `atempo`, `silencedetect`, `-c:v h264_mf`, `-c:a aac`).
   - **AI Video CLI (`belt` — `inference.sh`):** Required only for `ai-video-generation` / `image-to-video` commands (`belt app run ...`). **Status:** Not yet installed on this machine — install via `irm https://cli.inference.sh/install.ps1 | iex` and run `belt login` if needed (alternative: `gemini-omni-flash-api` plugin).
7. **Auto-Commit New Topics:**
   - Sau khi hoàn tất và kiểm tra xong toàn bộ file của một Topic mới, tự động `git add` thư mục Topic đó và `git commit -m "Add Topic <N>: <Tên Topic>"` (không tự `git push` trừ khi được yêu cầu).
