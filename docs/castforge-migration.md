# CastForge Integration

`Nitan Podcast` delegates reusable pipeline stages to the pinned `CastForge` dependency in `requirements.txt` while keeping show-specific ownership (Nitan MCP extraction, editorial prompts/voice, forum templates, GitHub Pages `docs/feed.xml` and `docs/episodes/*.mp3`, and the weekly self-hosted workflow) in this repository.

## Canonical boundary

- `run_pipeline.py` composes `castforge.pipeline` (`PipelineHooks`, `main`); reusable stages (`castforge.briefing`, `castforge.export`, `castforge.notebooklm_audio`) are imported directly with no local compatibility facades (enforced by `tests/test_workflow_safety.py`).
- Subscriber URLs (`docs/feed.xml`, `docs/episodes/weekly_meika_YYYY-Www.mp3`) and episode GUIDs (`nitan-podcast-YYYY-Www`) remain immutable (enforced by `tests/test_public_contract.py`).

## Local co-development

```bash
.venv/bin/pip install --no-deps -e ../castforge
.venv/bin/pytest tests/ -v
EXTRACTION_FIXTURE_PATH=fixtures/sample_extraction.json python run_pipeline.py --skip-briefing --dated
```
