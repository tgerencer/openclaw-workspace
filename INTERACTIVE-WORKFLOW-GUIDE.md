# Interactive Workflow Guide - Article Prep Debugger

## What's New

**New Portal Page**: `/app/article_writer_interactive`
- See each step's output in real-time
- Pause at any step
- Edit step outputs (JSON format)
- Resume with your edited outputs
- One-click "Test" button (no form filling needed)

---

## How to Use It

### 1. Access the Page
```
Portal URL: https://your-portal/app/article_writer_interactive
(appears on dashboard as "Article Prep Debugger")
```

### 2. Start the Workflow
Click the **"▶️ Test (Default Values)"** button
- No form to fill
- Uses sensible defaults:
  - Keyword: "small business cash flow management"
  - Brief: "Write a 300-word quick guide..."
  - Brand: Digital marketing agency

### 3. Watch Steps Execute (1-7)
Real-time output cards show:
- **Step 1**: Brand Intelligence → Shows parsed industry/business model
- **Step 2**: Keywords → Shows first 20 related keywords
- **Step 3**: Target Audience → Shows identified persona
- **Step 4**: Web Research → Shows SERP analysis
- **Step 5**: Reddit Research → Confirms insights gathered
- **Step 6**: Article Structure → Shows word count range & depth
- **Step 7**: Create Outline → **Shows section list** ⭐ KEY STEP

### 4. Pause After Outline (Step 7)
After Step 7 completes:
1. Click **"⏸️ Pause"** button
2. Status changes to "⏸️ Paused at Step 7"
3. ✏️ **Edit** button appears under each step

### 5. Edit the Outline (Step 7)
Click **✏️ Edit** on Step 7 card:
```json
{
  "outline_sections": [
    "Section 1 Title",
    "Section 2 Title",
    ...
  ],
  "section_count": 6,
  "target_word_count_range": "285-315"
}
```

**Edit the outline directly:**
- Change section count (e.g., from 6 to 3 sections)
- Modify section titles
- Reorder sections
- Keep JSON format valid

**Example**: Reduce from 6 sections to 2-3 for 300-word article:
```json
{
  "outline_sections": [
    "The Cash Flow Problem",
    "Your First Action: Create a 13-Week Forecast"
  ],
  "section_count": 2,
  "target_word_count_range": "285-315"
}
```

### 6. Resume Workflow
Click **"▶️ Resume"** button
- Continues from Step 8 onward
- Uses your edited outline
- Writer follows YOUR sections (not the overly-long one)
- Expected result: ~300-word article (not 1,700)

---

## Why This Works

1. **Direct Visibility**: See exactly what each agent produces
2. **Interrupt & Edit**: Pause before the writer consumes the outline
3. **Test Quickly**: Edit → Resume takes seconds per iteration
4. **Tune Agent Prompt**: Based on what you see, you can adjust the outliner's system prompt
5. **No Code Changes**: All tuning happens in the UI

---

## Use Cases

### Use Case A: Fix Word Count Overshooting
1. Run Test → Pause at Step 7
2. See outline with 6 sections
3. Edit to have 2-3 sections
4. Resume → Writer produces ~300 words (not 1,728)

### Use Case B: Tune Outline Agent Prompt
1. Run Test → Note what outline produces
2. Edit the outliner system prompt in `/home/vscode/article_writer/article_writer_workflow.py`
3. Run Test again → See different outline
4. Repeat until happy

### Use Case C: Test Different Outline Strategies
1. Run Test → Pause at Step 7
2. Edit outline #1, Resume, note results
3. Run Test again → Pause, try outline #2
4. Compare outputs to find best structure

---

## What Happens at Each Step

| Step | Agent | Output | Editable |
|------|-------|--------|----------|
| 1 | Extract Brand Intel | Industry, business model | ✏️ Yes |
| 2 | Keyword Generator | 70 keywords (showing first 20) | ✏️ Yes |
| 3 | Audience Identifier | Role, industry, seniority, goal | ✏️ Yes |
| 4 | Web Researcher | SERP analysis, research insights | ✏️ Yes |
| 5 | Reddit Researcher | Reader insights summary | ✏️ Yes |
| 6 | Length Designer | Word count range, depth, job | ✏️ Yes |
| 7 | Outliner | **Section list** ⭐ KEY | ✏️ Yes |
| 8 | Writer | *Hidden* (writes sections) | ❌ No |
| 9 | Intro Writer | *Hidden* (final title/intro) | ❌ No |

---

## Default Test Values

Change these in the HTML if you want different defaults:

**Current defaults** (in `article_writer_interactive.html`):
```javascript
target_keyword: "small business cash flow management",
client_brief: "Write a 300-word quick guide on cash flow...",
brand_intelligence: "Full-service digital marketing agency..."
```

To change: Edit the `startTest()` function in the HTML template.

---

## Technical Details

### State Files
Workflow outputs saved to:
```
/tmp/workflow_states/
├── {workflow_id}_outputs.json       (all step outputs)
├── {workflow_id}_pause              (pause request flag)
└── workflow_{workflow_id}_result.json (final result)
```

### Workflow State Manager
- Saves step outputs after each completion
- Checks for pause requests
- Supports editing outputs
- Tracks which step paused

### Backend Routes
```
POST /app/article_writer_interactive/start     → Begin workflow
GET  /app/article_writer_interactive/status    → Poll progress
POST /app/article_writer_interactive/pause     → Request pause
POST /app/article_writer_interactive/edit      → Save edited output
POST /app/article_writer_interactive/resume    → Continue
```

---

## Next Steps (Tom's Workflow)

### 1. Run a Test
```
Portal → Article Prep Debugger → Click "Test"
```

### 2. Watch Steps 1-7
See what the agents produce for your keyword.

### 3. Edit the Outline
Pause → Edit Step 7 → Adjust sections for 300-word target.

### 4. Resume & See Results
Resume → Steps 8-9 write article → Check word count.

### 5. Iterate
Repeat steps 1-4 with different outline structures until you find the pattern that works.

### 6. Tune the Outliner Prompt
Once you know what outline structure works, edit the `create_outline()` system prompt in the workflow to replicate it.

---

## Troubleshooting

**Q: Pause button doesn't appear**  
A: Wait for Step 7 to complete. It appears after Step 7 finishes.

**Q: Edit button gives "Invalid JSON" error**  
A: Your JSON syntax is wrong. Check:
- All strings in quotes
- All commas in place
- No trailing commas
- Brackets/braces balanced

**Q: Resume doesn't work after editing**  
A: Make sure your JSON is valid. Try copying the original, changing just one value, then saving.

**Q: Workflow doesn't start**  
A: Check browser console for errors. Ensure you're logged in. Refresh the page.

**Q: Outputs disappear after pause**  
A: They're saved but may not show in UI. Try refreshing the page.

---

## Commits Made

| Hash | Feature |
|------|---------|
| c5c00f3 | WorkflowStateManager for step persistence |
| 956d14b | Interactive UI + pause/resume/edit |
| 62467a8 | State manager integration for steps 3-6 |

---

## Summary

You now have a **visual, interactive debugger** for the article workflow. You can:
- ✅ See each step's output
- ✅ Pause before the writer runs
- ✅ Edit the outline (the problem source)
- ✅ Resume with your custom outline
- ✅ Test in seconds without refilling forms

This is your tool for tuning the outliner agent to produce properly-scoped outlines for 300-word articles.

**Ready to test?** Visit: `/app/article_writer_interactive` and click "Test"!
