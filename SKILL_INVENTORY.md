# Skill Inventory

Installed-skill checklist for machine alignment. Source of truth for what this machine runs; other machines align by reinstalling from the marketplace. Last verified 2026-12-14.

## Enabled skills (8)

| Skill | Display name | Source | Reinstall on another machine |
|---|---|---|---|
| kb-ritual | 知识库仪式与规则入口 | Self-built; authoritative source is this repo's `KB_RITUAL_SKILL.md` | Copy `KB_RITUAL_SKILL.md` to `~/.workbuddy/skills/kb-ritual/SKILL.md`; verify hash with the command in that file |
| delivery-quality-gate | AI交付质量闸门 | Marketplace | `search_and_install_skills` → install delivery-quality-gate |
| token-saver-pro | Token 节省器 | Marketplace | `search_and_install_skills` → install token-saver-pro |
| pdfkit-py | 腾讯文档 PDFKit | Marketplace | `search_and_install_skills` → install pdfkit-py |
| taste-os | Taste OS · 审美操作系统 | Marketplace | `search_and_install_skills` → install taste-os |
| workbuddy-docx | Word 文档创作与美化 | Marketplace | `search_and_install_skills` → install workbuddy-docx |
| workbuddy-model-advisor | 大模型推荐助手 | Marketplace | `search_and_install_skills` → install workbuddy-model-advisor |
| web-research-verify | 联网调研与信息核验 | Marketplace | `search_and_install_skills` → install web-research-verify |

## Disabled residual directories (not enabled, safe to leave or delete)

- `deep-thinking` — not enabled
- `markitdown` — not enabled
- `travel-planner-v2` — not enabled

## Notes

- Marketplace skills have no cross-machine sync mechanism; alignment is by reinstall per the table above. No backup-copy repo is maintained for them; marketplace updates supersede any local copy.
- kb-ritual is the only skill in the three-end sync system (GitHub authoritative → local copy → ima mirror).
- caveman was merged into kb-ritual rules and removed on 2026-12-12; do not reinstall it.
- `web-research-verify` (installed 2026-12-27) wraps the `bocha-web-search` MCP. When that connector is not bound, treat the skill as method reference only: report the missing connector, never simulate the MCP or silently substitute another provider. Its five reusable verification rules were promoted into the travel SOP and `PREFERENCES.md`.
