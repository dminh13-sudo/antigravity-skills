# Skills Manifest

| Repo | Loại | Dùng khi | Cách cài |
| :--- | :--- | :--- | :--- |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | MCP | Lưu trí nhớ dài hạn (Markdown / Obsidian) | `uvx basic-memory mcp` (thêm vào `mcp_config.json`) |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | MCP / Plugin | Chạy lệnh nặng trong sandbox, giảm token output | `npm i -g context-mode && context-mode setup` (plugin: [calvinxxw/context-mode-antigravity](https://github.com/calvinxxw/context-mode-antigravity), [Domush/antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode)) |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | CLI / MCP | Tự động hóa trình duyệt tiết kiệm token | `npm i -g agent-browser && agent-browser install` (MCP: `agent-browser mcp`) |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | CLI Proxy | Nén output các lệnh dev (`git`, `test`, `docker`...) | `winget install rtk-ai.rtk && rtk init -g --agent antigravity` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill / Rules | Chống over-engineering (YAGNI) | Copy `AGENTS.md` vào root project hoặc `skills/ponytail/SKILL.md` vào `.agents/skills/` |
| [Cuongyd196/auto-video-gen](https://github.com/Cuongyd196/auto-video-gen) | Project / Skill | Tạo video 9:16 (TikTok/Reels/Shorts) tự động từ URL bài báo/GitHub (Edge TTS tiếng Việt + motion graphics) | Cần Node.js 22+ & FFmpeg; `git clone https://github.com/Cuongyd196/auto-video-gen.git && cd auto-video-gen && npm install && cp .env.example .env.local` (có sẵn `.agents/skills`, chạy `/create-news-video <url>`) |
