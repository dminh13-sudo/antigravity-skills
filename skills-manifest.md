# Skills Manifest

| Repo | Loại | Dùng khi | Cách cài |
| :--- | :--- | :--- | :--- |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | MCP | Lưu trí nhớ dài hạn (Markdown / Obsidian) | `uvx basic-memory mcp` (thêm vào `mcp_config.json`) |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | MCP / Plugin | Chạy lệnh nặng trong sandbox, giảm token output | `npm i -g context-mode && context-mode setup` (plugin: [calvinxxw/context-mode-antigravity](https://github.com/calvinxxw/context-mode-antigravity), [Domush/antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode)) |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | CLI / MCP | Tự động hóa trình duyệt tiết kiệm token | `npm i -g agent-browser && agent-browser install` (MCP: `agent-browser mcp`) |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | CLI Proxy | Nén output các lệnh dev (`git`, `test`, `docker`...) | `winget install rtk-ai.rtk && rtk init -g --agent antigravity` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Skill / Rules | Chống over-engineering (YAGNI) | Copy `AGENTS.md` vào root project hoặc `skills/ponytail/SKILL.md` vào `.agents/skills/` |
