# Antigravity Skills

Kho lưu trữ các **Agent Skills** tùy chỉnh dành cho Antigravity.

## Cấu trúc thư mục

```text
antigravity-skills/
├── README.md
├── .gitignore
└── skills/
    └── <skill-name>/
        ├── SKILL.md          # Bắt buộc: Hướng dẫn chính kèm YAML frontmatter
        ├── scripts/          # Tùy chọn: Script hỗ trợ
        ├── references/       # Tùy chọn: Tài liệu tham khảo chi tiết
        ├── resources/        # Tùy chọn: Template hoặc tài nguyên kèm theo
        └── examples/         # Tùy chọn: Ví dụ minh họa
```

## Cách thêm một Skill mới

1. Tạo thư mục mới trong `skills/<ten-skill>/` (dùng chữ thường và dấu gạch ngang `-`, ví dụ: `skills/code-review/`).
2. Tạo file `SKILL.md` bên trong thư mục đó với YAML frontmatter gồm `name` và `description`:

```markdown
---
name: ten-skill
description: Mô tả ngắn gọn skill này làm gì và khi nào agent nên kích hoạt nó.
---

# Tên Skill

Viết hướng dẫn từng bước cho agent tại đây.
```

3. Commit và push lên GitHub:

```bash
git add .
git commit -m "Add <ten-skill> skill"
git push
```

## Cách sử dụng Skill trong dự án

- **Theo từng dự án (Workspace):** Copy thư mục skill vào `.agents/skills/<ten-skill>/` ở thư mục gốc của project.
- **Toàn cục (Global):** Copy thư mục skill vào `~/.gemini/config/skills/<ten-skill>/`.
