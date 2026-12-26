# Skills Manifest

## Cài thêm từ GitHub / CLI

| Repo | Loại | Dùng khi | Cách cài |
| :--- | :--- | :--- | :--- |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | MCP | Lưu trí nhớ dài hạn (Markdown / Obsidian) | `uvx basic-memory mcp` (thêm vào `mcp_config.json`) |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | MCP / Plugin | Chạy lệnh nặng trong sandbox, giảm token output | `npm i -g context-mode && context-mode setup` (plugin: [calvinxxw/context-mode-antigravity](https://github.com/calvinxxw/context-mode-antigravity), [Domush/antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode)) |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | CLI / MCP | Tự động hóa trình duyệt tiết kiệm token | `npm i -g agent-browser && agent-browser install` (MCP: `agent-browser mcp`) |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | CLI / Skill | Điều khiển ứng dụng desktop (Computer Use) bằng accessibility tree + ref, không cần chụp ảnh màn hình | `npm i -g agent-desktop` (hoặc `brew install agent-desktop`; có sẵn `skills/`) |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | CLI Proxy | Nén output các lệnh dev (`git`, `test`, `docker`...) | `winget install rtk-ai.rtk && rtk init -g --agent antigravity` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill / Rules | Chống over-engineering (YAGNI) | Copy `AGENTS.md` vào root project hoặc `skills/ponytail/SKILL.md` vào `.agents/skills/` |
| [Cuongyd196/auto-video-gen](https://github.com/Cuongyd196/auto-video-gen) | Project / Skill | Tạo video 9:16 (TikTok/Reels/Shorts) tự động từ URL bài báo/GitHub (Edge TTS tiếng Việt + motion graphics) | Cần Node.js 22+ & FFmpeg; `git clone https://github.com/Cuongyd196/auto-video-gen.git && cd auto-video-gen && npm install && cp .env.example .env.local` (có sẵn `.agents/skills`, chạy `/create-news-video <url>`) |
| [CK42BB/vox-explainer-skill](https://github.com/CK42BB/vox-explainer-skill) | Skill | Tạo video explainer phong cách Vox từ 1 prompt (kịch bản, keyframe, voiceover, ghép FFmpeg) | `git clone https://github.com/CK42BB/vox-explainer-skill .agents/skills/vox-explainer` (cần `ATLASCLOUD_API_KEY`, `ffmpeg`/`ffprobe` + `libass`, Python 3.10+ & `requests`) |
| [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion) | Skill | Tạo motion graphics bằng HTML (`index.html`) — opener, promo, kinetic typography, explainer | `git clone https://github.com/bangtutorial/bang-motion .agents/skills/bang-motion` |
| [cloveric/claude-drawing-skill](https://github.com/cloveric/claude-drawing-skill) | Skill | Vẽ minh họa bằng code Python (83 phong cách + draw-on GIF), không cần model sinh ảnh | `git clone https://github.com/cloveric/claude-drawing-skill .agents/skills/claude-drawing && pip install -r .agents/skills/claude-drawing/requirements.txt` (`numpy` + `Pillow`) |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Skill | Tạo video hoạt hình nghệ thuật bằng code (35+ phong cách, 9 ngữ pháp kể chuyện) | `npx skills add alchaincyf/huashu-art-motion` (hoặc `git clone https://github.com/alchaincyf/huashu-art-motion .agents/skills/huashu-art-motion`) |
| [google/adk-recipes](https://github.com/google/adk-recipes) | Skill / Recipe | Mẫu agent & plugin dọc dùng với ADK (có `SKILL.md`) | `git clone https://github.com/google/adk-recipes` (cần `google-adk`) |
| [google/agents-cli](https://github.com/google/agents-cli) | CLI / Skill | Tạo, eval và deploy AI agent lên Google Cloud | `uvx google-agents-cli setup` & `npx skills add google/agents-cli` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Skill | 26 engineering skills chuẩn production cho coding agent | `npx skills add addyosmani/agent-skills` (`--list` để chọn lẻ) |
| [genkit-ai/genkit](https://github.com/genkit-ai/genkit) | Framework / Skill | Framework xây dựng app AI agent (JS/Go/Python/Dart) | `npx skills add genkit-ai/skills` (chọn `--skill developing-genkit-js/go/python/dart`) |
| [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox) | MCP | MCP server mã nguồn mở kết nối database cho agent | `npx @toolbox-sdk/server --config tools.yaml` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Skill / CLI | Tạo & chỉnh sửa video bằng HTML rồi render ra MP4 cho coding agent | `npx skills add heygen-com/hyperframes` (chọn Core Skills, hoặc `npx hyperframes skills update`) |
| [blader/humanizer](https://github.com/blader/humanizer) | Skill | Xóa các dấu hiệu văn phong AI (dựa theo hướng dẫn Wikipedia) để văn bản tự nhiên như người viết | `npx skills add blader/humanizer` (hoặc copy `SKILL.md` vào `.agents/skills/humanizer/`) |
| [morluto/rea](https://github.com/morluto/rea) | Skill / MCP | Reverse engineer ứng dụng desktop, Android, web và binary gốc (dịch ngược hành vi & code) | `npx rea-agents setup` (cần Node.js; có sẵn `.agents/` & `mcp.json`) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Skill / CLI | Review, audit và tinh chỉnh thiết kế UI cho coding agent, phát hiện & loại bỏ AI slop trước khi ship | `npx impeccable install` (sau đó chạy `/impeccable init` trong Antigravity) |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Skill / CLI | Design intelligence để xây dựng giao diện UI/UX chuyên nghiệp đa nền tảng (hỗ trợ trực tiếp Antigravity) | `npm i -g ui-ux-pro-max-cli && uipro init --ai antigravity` (thêm `--global` để cài toàn cục) |
| [trycua/cua](https://github.com/trycua/cua) | CLI / MCP | Cua Driver — điều khiển GUI app desktop & trình duyệt chạy nền (macOS/Windows/Linux) không chiếm chuột/focus | macOS/Linux: `/bin/bash -c "$(curl -fsSL https://cua.ai/driver/install.sh)"`; Windows: `irm https://cua.ai/driver/install.ps1 \| iex` (plugin Antigravity: [WeZZard/antigravity-cua-driver](https://github.com/WeZZard/antigravity-cua-driver)) |
| [WeZZard/antigravity-flow](https://github.com/WeZZard/antigravity-flow) | Plugin / Skill | Kết nối Antigravity với Google Flow (làm phim & sáng tạo AI) qua trình duyệt tích hợp sẵn, không cần MCP ngoài | `agy plugin install https://github.com/WeZZard/antigravity-flow` |
| [BrowserMCP/mcp](https://github.com/BrowserMCP/mcp) | MCP / Extension | Cho phép AI agent điều khiển trực tiếp trình duyệt Chrome đang đăng nhập của bạn qua Chrome extension | Cài extension **Browser MCP** trên Chrome Web Store ([browsermcp.io](https://browsermcp.io)) + thêm `npx @browsermcp/mcp@latest` vào `mcp_config.json` |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | CLI / Skill | Giúp AI agent đọc & tìm kiếm Twitter/X, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu không tốn phí API | `uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip` *(không cài qua PyPI `pip`)* hoặc xem `docs/install.md` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Skill | Art direction & thiết kế frontend có gu, dùng ảnh tham chiếu và kiểm tra qua trình duyệt tránh UI AI đại trà | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` (hoặc bỏ `--skill` để cài cả bộ) |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | Skill / Plugin | Bộ skill sáng tạo & thử nghiệm từ team Gemini (`deep-research`, `gemini-frontend-design`, `nano-banana-parallax`) | `npx skills add google-gemini/demolab --skill deep-research` (hoặc cài toàn bộ) |
| [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) | Antigravity Plugin | Nâng cấp giao diện Antigravity 2.0 (9 ngôn ngữ, layout gọn, theo dõi context/cache, session branch, bảng usage local) | Tải [Releases](https://github.com/WhiteBr1ck/agy-powertools/releases) hoặc `git clone`, chạy `.\install.ps1` (Windows) / `./install.sh` (macOS/Linux) hoặc xem `docs/INSTALL_AGENT.md` |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Skill | Chống AI slop khi thiết kế UI (50 phong cách + tự rà soát bằng `sloplint`) | `npx skills add nutlope/hallmark` (thêm `-g` để cài toàn cục) |
| [heydamir/unslop](https://github.com/heydamir/unslop) | Skill | Sửa giao diện vibecode/đậm mùi AI có sẵn thành giao diện chuẩn thiết kế | `git clone https://github.com/heydamir/unslop .agents/skills/unslop` |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Skill | Biến ý tưởng, kế hoạch hoặc codebase thành sơ đồ tương tác (10 loại diagram, Architecture Diagnosis, PR walkthrough) | `npx skills add tt-a1i/archify` (hoặc `git clone --filter=blob:none https://github.com/tt-a1i/archify.git`) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | Skill / Rules | Bộ nguyên tắc coding chống các lỗi phổ biến của LLM (suy đoán bừa, sửa lan man, code thừa) dựa trên đúc kết của Andrej Karpathy | `npx skills add multica-ai/andrej-karpathy-skills` (hoặc copy `skills/` vào `.agents/skills/` / `CLAUDE.md` vào `AGENTS.md`) |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | CLI / Skill | CLI (`gws`) + bộ skill thao tác trực tiếp Google Workspace APIs (Drive, Gmail, Sheets, Docs, Calendar...) cho coding agent | `npm i -g @googleworkspace/cli` → `gws auth setup` & `gws auth login -s drive,gmail,sheets`; nạp skill: `npx skills add https://github.com/googleworkspace/cli` (hoặc Gemini CLI: `gemini extensions install https://github.com/googleworkspace/cli`) |

## Có sẵn trong Antigravity Plugins (bật trực tiếp, không cần clone)

| Plugin ID (Antigravity) | Repo gốc | Dùng khi |
| :--- | :--- | :--- |
| `chrome-devtools-plugin` (*Chrome DevTools*) | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Kết nối Chrome DevTools trực tiếp cho coding agent (debug, automation, Lighthouse) |
| `egm` (*Elephant-Goldfish Model*) | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Thiết kế kiến trúc & review kế hoạch/code với góc nhìn độc lập |
| `gemini-api` (*Gemini API*) | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Bộ skill cho Gemini API, SDK, Live API, Interactions API & Gemini API CLI |
| `stitch` (*Stitch Design*) | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Thiết kế UI trên canvas & chuyển đổi design-to-code với Stitch |
| `google-cloud-developer`, `google-developer-knowledge`, `firebase`, `flutter`, `android-cli-plugin`... | [google/skills](https://github.com/google/skills) | Bộ Agent Skills chính thức cho các sản phẩm & công nghệ của Google |
| `graphify` (*Graphify*) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Biến codebase, docs, SQL schemas thành knowledge graph để truy vấn & truy vết tác động thay đổi |
| `modern-web-guidance-plugin` (*Modern Web Guidance*) | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Bộ hướng dẫn chuẩn web hiện đại từ nhóm Chrome, Edge, Firefox & MDN |
| `superpowers` (*Superpowers*) | [obra/superpowers](https://github.com/obra/superpowers) | Quy trình lập trình chuẩn cho AI agent (brainstorm, plan, TDD, review, subagent) |

## Cấu hình MCP mẫu (`~/.gemini/config/mcp_config.json`)

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics", "--slim"]
    }
  }
}
```
