# Test Registry - All Available Tests

**Purpose**: Single source of truth for all tests, how to run them, and what they validate.  
**Standard**: All tests target 300-word articles (unless otherwise specified).

---

## Available Tests

### 1. Retry Fix - Standalone Test ✅
- **Name**: `test_retry_fix_standalone.py`
- **Path**: `/home/vscode/article_writer/test_retry_fix_standalone.py`
- **What It Tests**: Step 9 (write_introduction) with exponential backoff retry logic
- **Input**: Minimal hardcoded state (no pre-existing files needed)
- **Output**: Introduction + title (~300 words)
- **Command**:
  ```bash
  cd /home/vscode/article_writer
  source venv/bin/activate
  python test_retry_fix_standalone.py
  ```
- **Expected Result**: Success in 6-10 seconds, 250-350 word output
- **Result File**: `/tmp/test_retry_fix_standalone_result.json`
- **Status**: ✅ PASSING (tested 2026-02-11 13:35 UTC)
- **Notes**: No dependencies on prior workflow runs

### 2. Retry Fix - With State Test
- **Name**: `test_retry_fix.py`
- **Path**: `/home/vscode/article_writer/test_retry_fix.py`
- **What It Tests**: Step 9 using real workflow state
- **Input**: Requires `/tmp/article_state_before_step9.json` (created by workflow runs)
- **Output**: Introduction + title
- **Command**:
  ```bash
  cd /home/vscode/article_writer
  source venv/bin/activate
  python test_retry_fix.py
  ```
- **Expected Result**: Success in 6-10 seconds
- **Result File**: `/tmp/step9_test_result.json`
- **Status**: ⏳ READY (needs state file from prior workflow)
- **Notes**: Use if you want to test with real workflow output

### 3. Full Article Writer Workflow
- **Name**: Full workflow test (9 steps)
- **What It Tests**: Complete article generation (brand → keywords → audience → research → outline → write)
- **Input**: Via portal or direct API call
- **Output**: Full article (~2000 words, or custom target)
- **Command** (Portal):
  - Navigate to: https://nonchalant-pitchiest-karie.ngrok-free.dev
  - Login: username=`tom` / password=`admin123`
  - Click "Article Writer"
  - Fill in keyword + brief
  - Click "Start Workflow"
- **Command** (Direct):
  ```bash
  cd /home/vscode/article_writer
  source venv/bin/activate
  python -c "
  from article_writer_workflow import ArticleWriterWorkflow
  w = ArticleWriterWorkflow()
  result = w.run_workflow(
    target_keyword='test keyword',
    client_brief='test brief',
    brand_intelligence='test brand'
  )
  print(f'Words: {len(result[\"article_text\"].split())}')
  "
  ```
- **Expected Result**: ~300 words (for 300-word target), no hangs
- **Status**: ⏳ NOT YET TESTED (after retry fix deployed)
- **Notes**: First full test after hang fix

### 4. Full Article Editor Pipeline
- **Name**: Full editor pipeline test (11 steps)
- **What It Tests**: Complete article editing (tables, bullets, language, keywords, etc)
- **Input**: Article text + metadata
- **Output**: Polished article
- **Command** (Portal):
  - Navigate to: https://nonchalant-pitchiest-karie.ngrok-free.dev
  - Click "Article Editor"
  - Paste article text
  - Click "Start Editing"
- **Status**: ⏳ NOT YET TESTED (after hang fix)
- **Notes**: Test separately from writer first

### 5. Article Complete (Writer + Editor)
- **Name**: Full merged workflow test (20 steps)
- **What It Tests**: Write article → edit article (single pipeline)
- **Input**: Keyword + brief
- **Output**: Final polished article
- **Command** (Portal):
  - Navigate to: https://nonchalant-pitchiest-karie.ngrok-free.dev
  - Click "Article Complete"
  - Fill in keyword + brief
  - Click "Start"
- **Status**: ⏳ NOT YET TESTED (after hang fix)
- **Notes**: Integration test for both systems

### 6. AEO Graph Workflow
- **Name**: AEO workflow test (3 agents)
- **What It Tests**: Taxonomy discovery → question generation → auto/HITL classification
- **Input**: Site context
- **Output**: 1,080 questions (3 layers × 4 ICPs × 6 stages × 15 questions)
- **Command** (Portal):
  - Navigate to: https://nonchalant-pitchiest-karie.ngrok-free.dev
  - Click "AEO Graph"
  - Paste site context
  - Click "Generate"
- **Status**: ✅ NOT CHANGED (was working before)
- **Notes**: Validate hasn't broken

---

## Test Execution Plan (POST-FIX)

**Phase 1: Validate Hang Fix** (NOW)
- [ ] Run test #1 (Retry Fix Standalone) → should pass in 6-10s
- [ ] Commit result to memory

**Phase 2: Full Workflow Tests** (AFTER Phase 1)
- [ ] Run test #3 (Full Article Writer) with 300-word target
- [ ] Run test #4 (Full Article Editor) with 300-word input
- [ ] Run test #5 (Article Complete) with 300-word target
- [ ] Document word count accuracy issues

**Phase 3: End-to-End** (AFTER Phase 2)
- [ ] Run test #6 (AEO Workflow) to confirm no regressions
- [ ] Try portal workflow end-to-end
- [ ] Identify next blockers

---

## How to Add New Tests

1. Create test file in appropriate directory (`/home/vscode/*/test_*.py`)
2. Follow naming convention: `test_[feature]_[scenario].py`
3. Output result to `/tmp/test_[name]_result.json`
4. Include in result JSON:
   ```json
   {
     "status": "success|failed",
     "elapsed": 6.4,
     "word_count": 208,
     "target_range": "250-350",
     "within_range": false,
     "error": "if failed"
   }
   ```
5. Add entry to this file (TEST-REGISTRY.md)
6. Document in KNOWLEDGE-INDEX.md if it's a critical test

---

## Test Metrics

### Hang Test (Step 9)
- **Success Criteria**: Completes in <30 seconds (ideally 6-10s)
- **Failure Criteria**: Timeout > 30s OR error

### Word Count Test
- **Success Criteria**: 250-350 words (±5% of 300-word target)
- **Failure Criteria**: <250 or >350 words

### Full Workflow
- **Success Criteria**: Completes without hanging, produces expected output
- **Failure Criteria**: Any timeout, error, or empty output

---

## Result Tracking

All test results saved to `/tmp/` with format: `test_[name]_result.json`

Example:
```json
{
  "status": "success",
  "elapsed": 6.4,
  "word_count": 208,
  "target_range": "250-350",
  "within_range": false,
  "text": "...",
  "timestamp": "2026-02-11T13:35:00Z"
}
```

---

**Last Updated**: 2026-02-11 13:40 UTC  
**Updated By**: Speicus  
**Next Review**: After Phase 1 testing completes
