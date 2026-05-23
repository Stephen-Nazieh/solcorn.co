# SOLOCORN RUNTIME STANDARDS & CONSTRAINTS

## System Profile
- Host Engine: Apple Silicon macOS Native Binary Shell (128GB RAM Budget)
- Master Orchestrator: Python 3.x System Daemon Platform
- Core Inference Engine: Native oMLX Server (Bypassing Docker for Inference Optimization)
- Core API Endpoint: http://127.0.0.1:8000/v1 (Local loopback mapping only)

## Repository Rules
1. Never place heavy model weight frameworks, uncompressed raw footage, or data caches inside internal folders. All asset offloading must target the `/Volumes/YOUR_SSD_NAME/` USB4/Thunderbolt 4 external storage partition path.
2. Preserve all structured Markdown frontmatter blocks (`agent_id`, `model_target`, `type`) across all codebase optimization runs.
3. Force all programmatically generated post-production video timelines to output in strict compliance with the Apple Final Cut Pro XML (FCPXML v1.11+) schema standard. Do not fallback to non-native video formats.

## Third-Party Integrations

### obsidian-skills (GitHub: Stephen-Nazieh/obsidian-skills)
- **Status**: Fully integrated, adapted for local oMLX execution on port 8000.
- **Adaptations**: All cloud dependencies stripped (npm, external Obsidian CLI, web URLs). Core logic rewritten to route through `http://127.0.0.1:8000/v1`. All file operations map relatively to `02_CURRICULUM/compiled_wiki/`.
- **Skill Files**: `obsidian_power_user.md` (superset replacing 3 fragmented skills), `vault_scraper_skill.md`, `obsidian_vault_manager.md` now live in `01_SKILLS/.
- **Bridge Script**: `skills.py` provides the Python integration layer — vault CRUD, frontmatter parsing, tag/backlink queries, batch transforms, and raw source processing via local oMLX inference.
- **Tracking**: Actively monitoring internal vault data lanes (`compiled_wiki/`, `raw_sources/`).

### Skills-Pipeline (GitHub: Stephen-Nazieh/Skills-Pipeline)
- **Status**: Fully evaluated, filtered for redundancies, and integrated into the local 128GB production workspace.
- **Deduplication**: Obsidian markdown/bases/canvas skills from `obsidian-skills` were superseded by the superior `obsidian-power-user` skill; 3 duplicate files removed.
- **New Integrations**:
  - **SaaS Stack**: `nextjs_developer.md` (Next.js v16.2.1), `stripe_developer.md` (payments), `supabase_developer.md` (database/auth), `vercel_developer.md` (deployment) — all adapted with local oMLX frontmatter.
  - **YouTube Production Pipeline**: 6-agent pipeline (`youtube_research_agent.md`, `youtube_script_agent.md`, `youtube_seo_agent.md`, `youtube_visual_director.md`, `youtube_editor_brief.md`, `youtube_thumbnail_agent.md`) adapted for Solocorn's 4-channel monetization blueprint with channel-specific voice, visual identity, and output paths mapped to `03_ASSETS/_HANDOFF_FCP_CAPCUT/projects/`.
- **Adaptations**: All `[Channel]`/`[Creator]` placeholders replaced with Solocorn identity. Blockchain/AI-generic language replaced with Solocorn domains (GCP, AP Statistics, XTTS v2, ambient loops). All file output paths mapped to local workspace lanes.
- **Bridge Impact**: No Python utilities to merge (repo is markdown-only), but `skills.py` remains the active integration layer for all vault and pipeline operations.

### zotero-mcp-skill (GitHub: Stephen-Nazieh/zotero-mcp-skill)
- **Status**: Deployed natively as a local research tool, giving the scriptwriting roster direct, context-aware access to personal research libraries and academic source material.
- **Adaptations**: Logseq output format replaced with direct `02_CURRICULUM/compiled_wiki/bibliographies/` ingestion. Claude Desktop/Code environment detection replaced with unified local oMLX routing via `http://127.0.0.1:8000/v1`. File save paths remapped from `/Users/niyaro/Desktop/` to local workspace lanes.
- **Skill File**: `zotero_research_scout.md` lives in `01_SKILLS/`, teaching multi-strategy search (semantic via oMLX, keyword via SQLite, author, tag, annotation) with Chinese-English bilingual support.
- **Bridge Integration**: `skills.py` now includes 10 Zotero functions: `search_zotero_semantic`, `search_zotero_keyword`, `search_zotero_author`, `search_zotero_by_tag`, `search_zotero_annotations`, `get_zotero_tags`, `get_zotero_collections`, `export_zotero_bibliography`, `translate_zotero_text`, plus auto-detection of the macOS Zotero SQLite database at `~/Library/Application Support/Zotero/Profiles/*/zotero.sqlite`.
- **Tracking**: Actively indexing local Zotero library into the compiled wiki knowledge graph.

### agency-agents (GitHub: Stephen-Nazieh/agency-agents)
- **Status**: Select high-velocity assets and structural playbook runbooks natively adapted, filtered for redundancies, and fully integrated into the studio environment.
- **Deduplication**: Discarded all enterprise, financial, academic, game-development, paid-media, product, project-management, sales, support, testing, and specialized/generic support roles. Retained only engineering and China-market marketing assets.
- **New Integrations**:
  - **Engineering**: `engineering_devops_automator.md` (local CI/CD for content pipelines, Apple Silicon optimization), `engineering_sre.md` (SLOs for oMLX inference, 128GB memory monitoring, FCPXML validity tracking).
  - **China Marketing**: `marketing_bilibili_strategist.md` (danmaku engagement, 科技区/知识区 optimization), `marketing_xiaohongshu_specialist.md` (lifestyle brand building, study setup aesthetic), `marketing_china_localization.md` (7-platform trend intelligence, GTM phase gates), `marketing_short_video_coach.md` (CapCut/FCP/DaVinci/Motion pipeline for educational content).
- **Handoff Template Integration**: Extracted NEXUS handoff metadata syntax from `strategy/coordination/handoff-templates.md` and merged generation logic into `solocorn_media_bridge.py` as two functions: `generate_agent_handoff()` (standard agent-to-agent handoff with metadata tables) and `generate_qa_verdict()` (PASS/FAIL verdict documents with retry tracking and escalation logic).
- **Studio Launch Playbook**: Created `studio_launch_playbook.md` synthesizing all 7 NEXUS phase playbooks (0-6) into a Solocorn-specific production methodology governing how scriptwriter and asset generator agents validate curriculum data (`02_CURRICULUM/compiled_wiki/`) before initiating FCPXML compilation lines. Features the Script→Edit→Review loop, parallel build tracks, and 6 phase gates with GO/NO-GO/PIVOT decisions.
- **Adaptations**: All generic cloud references replaced with local paths. All external model endpoints routed to `http://127.0.0.1:8000/v1`. All file operations mapped to `02_CURRICULUM/compiled_wiki/` and `03_ASSETS/_HANDOFF_FCP_CAPCUT/`.
- **Tracking**: Engineering agents monitor oMLX server health and pipeline reliability. Marketing agents track China-platform engagement metrics and trend signals.

## Playbook & Regional Execution Rules

- **Playbook Validation Mandate**: Before executing or optimizing any scriptwriting agent, verify that its internal logic conforms to the validation gates defined in `01_SKILLS/studio_launch_playbook.md` to ensure data integrity before initiating media compilation lines.
- **Regional Formatting Guardrail**: When updating the Bilibili or Xiaohongshu strategist engines, ensure all visual and aspect ratio configurations explicitly preserve local Chinese mobile media distribution guidelines and algorithmic tagging standards.