# Knowledge Index - Quick Reference After Reboot

**Purpose**: Fast lookup for everything we know without massive context loading.  
**Use**: After reboot, read this file first to orient yourself, then access specific files as needed.

---

## 🎯 Current Status (2026-02-11 13:35 UTC)

**Hanging Issue**: ✅ FIXED (Python-level retry wrapper, commit ce9688d)  
**Test Status**: ✅ PASSING (6.4 seconds, no hang)  
**Next**: Fix word count accuracy (300-word test target)

---

## 📋 Quick Lookup

### Tests & Validation
| What | File | Purpose | Command |
|------|------|---------|---------|
| Retry fix (standalone) | `/home/vscode/article_writer/test_retry_fix_standalone.py` | Tests step 9 with retry logic | `cd /home/vscode/article_writer && source venv/bin/activate && python test_retry_fix_standalone.py` |
| Retry fix (from state) | `/home/vscode/article_writer/test_retry_fix.py` | Tests step 9 using saved workflow state | Requires prior workflow run |
| Full workflow test | `/home/vscode/aeo_portal/test_article_writer.py` | Full article_writer workflow | Via portal or direct |
| Merged workflow test | `/home/vscode/aeo_portal/test_article_complete.py` | Full write+edit pipeline | Via portal or direct |

### Debugging & Research Documents
| Topic | File | Contains |
|-------|------|----------|
| Hanging issue (ROOT CAUSE) | `memory/hanging_fix_20260211.md` | Root cause analysis + Python-level retry solution |
| OpenAI SDK timeout issues | `memory/openai_hanging_research.md` | Research on known SDK issues |
| Article complete diagnostics | `memory/article_complete_diagnostic.md` | Analysis of merged workflow |
| Feature roadmap | `memory/article_complete_features.md` | 3 features to build (visibility, editing, instructions) |
| Git baseline info | `memory/git_baseline_20260211.md` | What was committed to git + why |

### Project Context
| File | Purpose |
|------|---------|
| `PROJECT-STATUS.md` | Current state of everything (apps, issues, next steps) |
| `MEMORY.md` | Long-term memory (rules, decisions, lessons learned) |
| `memory/YYYY-MM-DD.md` | Daily notes (what happened each day) |
| `ORIGINALS/` | Original source files (before any modifications) |

### Code Locations
| App | Location | Purpose |
|-----|----------|---------|
| Portal | `/home/vscode/aeo_portal/` | Flask web UI (login, 3-app launcher, progress) |
| Article Writer | `/home/vscode/article_writer/` | 9-step workflow (brand → keyword → outline → write) |
| Article Editor | `/home/vscode/article_editor/` | 11-step editor pipeline (tables, bullets, language, etc) |
| AEO Workflow | `/home/vscode/aeo_workflow/` | 3-agent taxonomy → questions → auto/HITL classification |
| Merged Pipeline | `/home/vscode/article_complete/` | Combined writer + editor (20 steps) |
| Git Repo | `/home/vscode/.git` | Version control (baseline + all commits) |

---

## 🚨 Known Blockers & Fixes

### ✅ FIXED: Article Writer Hanging at Step 9
- **Root Cause**: SDK's `max_retries` doesn't work with custom `httpx.Timeout`
- **Fix**: Python-level exponential backoff (5s, 10s, 20s waits)
- **Commit**: `ce9688d` "CRITICAL FIX: Replace SDK max_retries with Python-level exponential backoff"
- **File**: `/home/vscode/article_writer/article_writer_workflow.py` (lines 6-15, 86-124)
- **Validation**: Run `test_retry_fix_standalone.py` — expects 6-10 second completion

### ⚠️ TODO: Word Count Overshooting
- **Problem**: 1000-word request → 3,044 words (outline too aggressive)
- **Solution**: Constrain outline step 7 to ~90% of target
- **Priority**: High (quick fix)
- **Impact**: Articles will meet word count targets

### ⚠️ TODO: Agent Output Visibility
- **Problem**: Portal only shows step counter, not final article in progress
- **Solution**: Display polished article as editor runs (real-time updates)
- **Priority**: Medium
- **Impact**: Better UX, see work-in-progress

### ⚠️ TODO: Output Editing + Restart
- **Problem**: Can't pause workflow to edit an intermediate output
- **Solution**: Add pause button, edit interface, resume from that step
- **Priority**: Medium
- **Impact**: Fix articles mid-workflow without restarting

### ⚠️ TODO: Agent Instruction Editor
- **Problem**: Can't view/edit system prompts from UI
- **Solution**: Add page to view/edit each step's instructions
- **Priority**: Low
- **Impact**: Customize editor behavior without code changes

---

## 📊 Test Standards (FROM NOW ON)

**All tests use 300-word article targets** (per Tom 2026-02-11 13:33 UTC):
- Faster feedback loop
- Easy to spot issues
- More realistic for quick validation
- Word count: target 250-350 words (±5%)

**Test result format**: Always save to `/tmp/test_*_result.json` with:
- `status`: "success" or "failed"
- `elapsed`: time in seconds
- `word_count`: output word count
- `target_range`: expected range
- `within_range`: boolean
- `error`: if failed

---

## 🔄 After Reboot: Quick Checklist

1. **Read this file** (KNOWLEDGE-INDEX.md) ← you are here
2. **Check PROJECT-STATUS.md** for latest state
3. **Read memory/YYYY-MM-DD.md** (today's date) for recent context
4. **Read memory/YYYY-MM-DD.md** (yesterday) if needed for continuity
5. **Access specific files** from Quick Lookup above as needed

**Goal**: Orient in <2 minutes without loading massive context.

---

## 📝 What We Don't Lose

- **Git history**: All commits preserved (baseline + fixes)
- **Original code**: ORIGINALS/ folder has unmodified versions
- **Test results**: `/tmp/test_*.json` files
- **Debug logs**: `/tmp/article_*.log` files
- **Research**: memory/*.md files with detailed findings

---

## 🔗 External Resources

- **Portal**: https://nonchalant-pitchiest-karie.ngrok-free.dev
- **Test credentials**: username=`tom`, password=`admin123` (admin) or `guest123` (guest)
- **GitHub issues**: OpenAI #1134 (max_retries with custom timeout bug)

---

**Last Updated**: 2026-02-11 13:40 UTC  
**Maintained By**: Speicus (AI assistant)  
**Format**: YAML-compatible markdown for easy parsing if needed later
