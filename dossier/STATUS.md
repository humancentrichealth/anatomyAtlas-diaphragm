# Asset status — diaphragm

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `diaphragm` |
| system | respiratory, muscular |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/diaphragm.vibe` (21008 bytes) |
| working_dir | `working/diaphragm/` |
| working_10d_bytes | 4021888 |
| stills_present | true |
| teaching_cut | working/diaphragm/  
  stamp `20261202-131326-218371-45420-c04cbd7c`  
  HMC SHA-256 `7fbca9fd6c6352e5f72d9193ec7bb024cbb2ea12c979b9dc80490aa27864e5ac` |
| named_parts | dome, central tendon, caval hiatus, oesophageal hiatus, aortic hiatus |
| recipe | dome loft minus underside cavity, remesh 0.55 CC1 clay r=9.4 then 9.8; sequential solid-cylinder subtracts (caval, oesophageal, aortic); named central-tendon overlay minus caval; three named hiatus overlay rings; coronal bisect fill_cap false. compile_emf [6,6,6]. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named dome, central tendon and three hiatuses so a welfare conversation can point at breathing effort, caval obstruction, hiatus hernia (oesophageal), or aortic passage at T12.

## Evidence

Native named stills show a red muscle dome with a cream central-tendon patch on the crown (right cupola slightly higher). Live front/three-quarter barely read the hiatus rings; the caval overlay sits as a small chimney on the tendon. Native cutaway front and three-quarter stills name the three openings: blue caval hole in the tendon, pink oesophageal opening at the tendon–muscle join, red aortic overlay on the posterior muscle. Dome is still a shallow saucer. Not pathology-grade. Not promoted.

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Raise the dome; make caval / oesophageal / aortic rings readable on the live superior surface (rings, not a chimney); keep the tendon as the seat of the caval opening.

## History

- 2026-12-02 — Independent supervisor confirmed **teaching_cut** (dome, tendon, three hiatuses on cut). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R2-AIRWAY teaching CAD v1 produced. Native stills opened. Alleged **teaching_cut**. Visual gate **FAIL**. EXIT=0.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 4068 bytes. Working `.10d` 10368 bytes.
