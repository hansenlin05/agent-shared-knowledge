# Skill Inventory

Installed-skill checklist for machine alignment. Source of truth for what this machine runs; other machines align by reinstalling from the marketplace. Last verified 2026-12-29.

## Enabled skills (9)

| Skill | Display name | Source | Reinstall on another machine |
|---|---|---|---|
| kb-ritual | 知识库仪式与规则入口 | Self-built; authoritative source is this repo's `KB_RITUAL_SKILL.md` | Copy `KB_RITUAL_SKILL.md` to `~/.workbuddy/skills/kb-ritual/SKILL.md`; verify hash with the command in that file |
| delivery-quality-gate | AI交付质量闸门 | Marketplace | `search_and_install_skills` → install delivery-quality-gate |
| token-saver-pro | Token 节省器 | Marketplace | `search_and_install_skills` → install token-saver-pro |
| pdfkit-py | 腾讯文档 PDFKit | Marketplace | `search_and_install_skills` → install pdfkit-py |
| taste-os | Taste OS · 审美操作系统 | Marketplace | `search_and_install_skills` → install taste-os |
| deep-thinking | 深度思考编排器 | Marketplace | `search_and_install_skills` → install deep-thinking |
| markitdown | MarkItDown | Marketplace | `search_and_install_skills` → install markitdown |
| travel-planner-v2 | AI旅行规划师 | Marketplace | `search_and_install_skills` → install travel-planner-v2 |
| workbuddy-docx | Word 文档创作与美化 | Marketplace; disable attempt refused on 2026-12-29 (builtin suite shares the `name`) | `search_and_install_skills` → install workbuddy-docx |

## Disabled skills (2)

- `web-research-verify` — switched off 2026-12-29. Its five verification rules were promoted into `PREFERENCES.md` and the travel SOP; the Bocha MCP wrapper was never bound on this machine.
- `workbuddy-model-advisor` — switched off 2026-12-29. Model choice is fixed; the recommendation card interrupted the workflow, and model-recommendation requests are already covered by the ritual's stop point.

## Notes

- Marketplace skills have no cross-machine sync mechanism; alignment is by reinstall per the table above. No backup-copy repo is maintained for them; marketplace updates supersede any local copy.
- kb-ritual is the only skill in the three-end sync system (GitHub authoritative → local copy → ima mirror).
- caveman was merged into kb-ritual rules and removed on 2026-12-12; do not reinstall it.
- `token-saver-pro` stays enabled: it compresses the input side (tool output, JSON, large files). The absorbed-and-removed skill was caveman (output wording), not token-saver-pro.
- `web-research-verify` wraps the `bocha-web-search` MCP. When that connector is not bound, treat the skill as method reference only: report the missing connector, never simulate the MCP or silently substitute another provider.
- Disabling the user-level `workbuddy-docx` through `skill_management` is rejected because a builtin suite uses the same `name`; the tool sees it still enabled after the update. Switch it off in the skill settings UI or remove only the user-level directory. The builtin Word suite stays available either way.
