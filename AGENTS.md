# Nitan Podcast

- Show-specific repo owning Nitan/USCardForum MCP extraction, `editorial/category_voice.yaml`, forum drafts, GitHub Pages RSS/MP3 assets, and the Sunday self-hosted runner workflow; reusable stages live in `castforge`.
- Never alter historical `docs/feed.xml` URLs, GUIDs (`nitan-podcast-<YYYY-Www>`), or `docs/episodes/weekly_meika_<YYYY-Www>.mp3` assets (verified by `tests/test_public_contract.py`).
- Keep runner secrets (`~/.nitan-podcast/.env`) and NotebookLM Playwright auth outside git.
