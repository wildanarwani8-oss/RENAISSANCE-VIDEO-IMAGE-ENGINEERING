# CP-01 — Visual Intake QC: Pak Guru Aidan

**Status:** PARTIAL PASS — visual reference pack received; production rigging is not ready.  
**Branch:** `qc/pak-guru-aidan-cp01`  
**Base commit:** `2d9839f8ceda47d5e44ede7b965662802bad8ee1`  
**QC scope:** visual review of the seven uploaded JPG sheets and repository placement. This is not a PSD/layer-structure inspection, animation test, or Founder approval of the final Master Character.

## 1. Intake inventory

| Asset | Repository path | Result |
|---|---|---|
| Turnaround | `02-character-sheets/01-turnaround-sheet.jpg` | RECEIVED — front, 3/4, side, back views |
| Expression | `02-character-sheets/02-expression-sheet.jpg` | RECEIVED — eight facial expressions |
| Pose library | `02-character-sheets/03-pose-library.jpg` | RECEIVED — useful body/acting poses |
| Hand gestures | `02-character-sheets/04-hand-gesture-library.jpg` | RECEIVED — pointing, open hand, holding/writing and thinking gestures |
| Lip-sync | `02-character-sheets/05-lip-sync-library.jpg` | RECEIVED — mouth-shape reference; viseme mapping still needed |
| Character details | `02-character-sheets/06-character-detail-sheet.jpg` | RECEIVED — face, glasses, facial hair, clothing and accessories |
| Rigging breakdown | `03-rigging-breakdown/01-rigging-breakdown.jpg` | RECEIVED — visual component guide only; not a production-ready layered rig |

All seven files are present in their intended folders. The `01-reference/` folder currently contains only its README; original real-life reference photos have not been uploaded there yet.

## 2. Visual QC

### PASS — usable as design references
- Core identity reads consistently as an adult male character with swept dark hair, dark rectangular glasses, black suit/vest and white open-collar shirt.
- Turnaround provides the minimum directional views needed to guide future cleanup.
- Pose and hand-gesture sheets provide a useful starting acting library.
- Character-detail sheet records important costume and accessory cues.

### REVISION REQUIRED
1. **Facial identity consistency:** moustache and light beard/stubble need a single clear design standard across front, profile and expression drawings. Avoid the facial hair disappearing or changing shape between views.
2. **Turnaround alignment:** before production, normalize head height, shoulder line, body scale, foot baseline and camera angle across views.
3. **Expression sheet:** preserve glasses geometry, eye spacing, nose and facial-hair silhouette while changing expressions.
4. **Lip-sync:** map the current mouth drawings to a defined viseme set (at minimum closed/rest, MBP, AI, E, O, U, FV, L/th) and export each mouth element cleanly.
5. **Rigging:** current JPG is flattened. It does not prove separate transparent parts, hidden joint overlaps, pivots, or a working hierarchy.

## 3. Production gate — required before rigging

Deliver a layered source file (`.psd`, `.kra`, or `.ora`) plus transparent PNG exports, where possible, for:
- head/face, hair, eyebrows, eyes, eyelids, nose, mouth and glasses;
- torso, shirt, vest, jacket and neck;
- upper/lower arms and hands, separated left/right;
- upper/lower legs and shoes, separated left/right;
- watch and other costume details as independent elements where they move.

Every moving part must have clean edges, sensible overlap behind joints, clear left/right naming and an indicated pivot/hinge point. Keep a full assembled preview and preserve the editable source file.

## 4. Acceptance criteria for the next checkpoint

- [ ] Real-life reference photos uploaded to `01-reference/`.
- [ ] Founder confirms the preferred facial-hair treatment and any likeness corrections.
- [ ] Corrected turnaround has consistent proportions and identity.
- [ ] Expression and viseme sheets preserve the same face/glasses design.
- [ ] Layered rigging source opens successfully and has independently selectable parts.
- [ ] Transparent exports have no unwanted background, clipped edges or missing overlap.
- [ ] Founder explicitly approves the Master Character before anything is placed in `05-approved-master/`.

## 5. Decision

**Do not label the current pack as final Master Character.**  
Use the six character sheets as visual development references. Use the rigging JPG as a component-layout guide only. No source asset was overwritten or deleted during this QC.

## 6. Next action

Upload the original reference photos to `01-reference/`. Then provide a layered PSD/KRA/ORA rigging source (or transparent separated PNG parts). The next review can compare the drawn face directly against the real reference and verify actual layer structure.

---
QC record: CP-01. Review is limited to the assets currently present in this repository.
