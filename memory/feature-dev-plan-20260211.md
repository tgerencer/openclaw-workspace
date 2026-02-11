# Feature Development Plan - 2026-02-11 14:00 UTC

## Decision: Don't Constrain Agent Word Counts

**Rationale**: Quality suffers with hard word count caps. Inference-based adjustments work better.

**Tom will tune**: Manually adjust outliner agent prompt to fix word count production.

**Why this is right**: Agent engineering is delicate. Code constraints break nuance.

---

## Investigation: Article Length Designer

**Hypothesis**: Step 6 (design_article_length) might be setting wrong target ranges.

If it's outputting `"1500-2000 word range"` for a 300-word request:
- Outline step (7) creates sections for 1500-2000 word article
- Writer follows outline → produces 1500-2000 words
- Result: 1,728 words instead of 300

**Next**: Check what article_length designer actually outputs for 300-word request.

---

## Feature Development: Interruption + Editing UI

### What to Build

1. **Real-time Step Output Display**
   - Show JSON output of each completed step
   - Display in collapsible cards (Step 1, Step 2, etc.)
   - Auto-expand latest step
   - Steps 1-7 only (brand intelligence → outline)

2. **Pause Button**
   - Click "Pause" to stop after current step completes
   - Disable all step buttons until resumed
   - Show "Paused at Step X" indicator

3. **Output Editing**
   - Click "Edit" on any step's output
   - Opens JSON editor (or formatted text editor)
   - Save edits back to step output
   - Validate JSON format

4. **Restart from Point**
   - "Resume from Step X" button appears after edit
   - Skips steps 1-X
   - Uses edited step X output as input to step X+1
   - Continues rest of workflow

5. **Test Button with Defaults**
   - Single "Test" button on page
   - No input fields needed
   - Pre-filled values:
     - target_keyword: "small business cash flow management"
     - client_brief: "Write a 300-word article targeting small business owners..."
     - brand_intelligence: "KingFish Media is a full-service digital marketing agency..."
     - (other fields pre-populated from config)
   - One click → starts workflow

### What NOT to Show

- ❌ Article Writer step outputs (steps 8-9)
- ❌ Article Editor step outputs (steps 10-20)
- ❌ Final article text
- Only article prep + outline (steps 1-7)

---

## Implementation Plan

1. **Update portal app.py**:
   - Add `/api/workflow/status` endpoint (returns current step + outputs)
   - Add `/api/workflow/pause` endpoint
   - Add `/api/workflow/edit` endpoint (save edited step output)
   - Add `/api/workflow/resume` endpoint (with edited step outputs as input)
   - Modify workflow execution to check for pause/resume signals

2. **Update portal HTML/UI**:
   - Create step output display cards
   - Add pause button
   - Add edit button per step
   - Add resume button
   - Create "Test" button with no inputs

3. **Test the flow**:
   - Start workflow with "Test" button
   - Verify each step output appears
   - Pause after step 4
   - Edit step 4 output
   - Resume from step 5 with edited input
   - Verify workflow continues and completes

---

## Why This Approach Works

- **Transparency**: Tom sees exactly what each agent is producing
- **Control**: Can pause and inspect before continuing
- **Debugging**: Edit outputs to test different scenarios
- **Autonomy**: Tom tunes agents without code changes
- **Efficiency**: Test button = instant validation

---

## Next: Check Article Length Designer Output

Before building UI, let's confirm the hypothesis:

```python
# Quick test: What does step 6 output for 300-word request?
# Look at: article_params.target_word_count_range
# Expected: "285-315" (for 300-word target)
# Actual: ???
```

If it's outputting something like "1500-2000", that's the cascade source.

---

## Commits to Make

1. Feature investigation: Check article_length_designer output
2. Portal feature development: Step output display + pause/resume
3. Test with feature enabled

---

**Status**: Ready to investigate article_length_designer, then start UI development.
