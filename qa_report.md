# ep01 QA Report

Verdict: **PASS WITH MINOR ACCEPTED TEXT VARIATIONS**

## Objective Checks

- Panel count: 54/54 PASS.
- PNG integrity: PASS, all files have valid PNG signatures and nonzero size.
- MD5 duplicate check: PASS, zero duplicate groups.
- Render queue: P-W01 through P-W11 PASS.
- Assembly viewer: PASS, 54 image nodes in Chrome DOM.
- Release viewer: PASS, 54 image nodes in Chrome DOM.
- HTML overlay check: PASS, no overlay classes, pending markers, or Korean story dialogue in DOM text.

## Visual Review

- Character continuity: PASS.
- Location continuity: PASS.
- Korean baked text readability: PASS.
- Twist delivery: PASS. The station sequence, notes, handwriting comparison, 17:42 clock, and final narration form a coherent cliffhanger.

## Accepted Variations

- `panel_021`: wording simplified but remains readable and semantically faithful.
- `panel_024`: wording simplified but remains readable and semantically faithful.
- `panel_026`: wording shortened but preserves the investigative beat.

## Evidence

- All-panel file gate: `.omo/ulw-loop/evidence/ep01-all-panels-filegate.json`
- Final static scan: `.omo/ulw-loop/evidence/ep01-final-static-scan.json`
- Manual QA matrix: `.omo/evidence/ep01-manual-qa-matrix.md`
- Assembly Chrome check: `.omo/ulw-loop/evidence/ep01-assembly-chrome.json`
- Release Chrome check: `.omo/ulw-loop/evidence/ep01-release-chrome.json`
- Assembly screenshot: `.omo/ulw-loop/evidence/ep01-assembly-chrome.png`
- Release screenshot: `.omo/ulw-loop/evidence/ep01-release-chrome.png`
- Wave contact sheets: `.omo/ulw-loop/evidence/ep01-P-W05-contact.png` through `ep01-P-W11-contact.png`
