# Professor Revision Record — December 2026

**Project:** Teaching in the Moment  
**Repository:** tcandre2-maker/teaching-in-the-moment  
**Implementation branch:** main

## Professor recommendations and implementation

### 1. Strengthen pre- and post-assessment distractors
- Updated the 20-item diagnostic and 20-item final assessment.
- Each item has four options: one keyed answer and three clinically plausible distractors.
- Distractors reflect realistic errors such as premature prompting, overgeneralization, inaccurate scoring, plan drift, and inappropriate changes to response requirements.
- Correct-answer positions are balanced across A–D (five per position in each assessment).

### 2. Expand clinical judgment decision practice
- Six Section 5 clinical decision pathways now present five connected decisions each.
- The initial response changes the next scenario route; subsequent decisions address response or recovery, plan boundaries, scope/consultation, and objective documentation.
- Each decision provides explanatory feedback; completed pathways include a review and restart option.

### 3. Make learning objectives measurable and place them before the diagnostic
- Added a learner-facing objectives screen between Welcome and the pre-assessment.
- Conditions: realistic fictional ABA-session descriptions and relevant excerpts from current, BCBA-authorized treatment plans.
- Objectives 1–3 each include a target of at least 4/5 correct.
- Objective 4 includes the critical target of all 5/5 scope/consultation items correct.
- The existing final mastery rule remains at least 16/20 correct and all five designated scope/consultation items correct.

### 4. Restore approved illustrations in the current lesson sequence
- Welcome: Image 2.
- Section 1: Images 7 and 1.
- Section 2: Image 3.
- Section 3: Image 8.
- Section 4: Image 4.
- Section 5: Image 5.
- Each approved scene illustration is referenced once. Image 6 / the transit-kiosk illustration and alternate legacy scene images are not referenced by learner-facing HTML.

### 5. Repair hosted media paths and narration controls
- Image and narration URLs now use absolute paths rooted at /teaching-in-the-moment/ and a version query string to avoid stale cached assets.
- The narration player now uses a native HTML audio control after a learner selects Play.
- Visible status text reports loading, playback, pause, completion, or failure.
- If automatic playback does not start or a file cannot load, the learner can use the native player or open the narration file directly.
- Transcripts remain available as an equivalent text alternative.

## Verification performed before commit

- 20 diagnostic items and 20 final items present.
- All 40 items have four answer options.
- Correct-answer positions are balanced 5/5/5/5 across A–D in both assessments.
- Six Section 5 clinical decision pathways are present; each renders five connected decisions.
- Seven approved scene illustrations are referenced exactly once; the Skill Builders ABA logo is separate.
- All 51 narration references correspond to files in the packaged narration directory; all MP3 files passed local media-file inspection.
- Both inline JavaScript blocks passed node --check.

## Remaining release checks

- Confirm the new GitHub Pages deployment completes successfully.
- Open the hosted course in a normal browser and verify the welcome illustration, all seven images, and narration playback.
- Complete a full five-decision walkthrough for each Section 5 case and a complete pre/post assessment run.
- Have a qualified BCBA review the question keys, distractors, and clinical consequences.
- Complete keyboard, mobile, cross-browser, and accessibility checks before claiming full release readiness.
