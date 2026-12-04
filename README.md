# greenprint notes

Medical study notes built with the **Greenprint** design system, published as plain
static HTML. Same palette, same block vocabulary and same rules as the A4 PDF notes —
just rendered for a screen instead of paper.

- `index.html` — the note index (generated; do not hand-edit)
- `notes/<slug>.html` — one self-contained note per file (inline CSS, inline logo,
  no JavaScript, no external requests)
- `notes.json` — machine-readable mirror of the index

## Viewing it

Served from the build machine by `python3 -m http.server` on `127.0.0.1:8791` and
published through a Cloudflare tunnel (`greenprint-tunnel.service`). Open the tunnel URL
from `journalctl --user -u greenprint-tunnel -n 50`.

Note: the quick-tunnel URL changes whenever the tunnel restarts. To pin it to a domain,
create a named tunnel once (`cloudflared tunnel login`, `cloudflared tunnel create
greenprint`, map `notes.<your-domain>` to `http://127.0.0.1:8791`) and swap the service
command.

## Adding a note

Notes are generated, not typed by hand. On the build machine:

```bash
cd ~/.hermes/skills/note-taking/greenprint-web
python3 my_note.py            # writes into the site's notes/ folder
python3 scripts/build_index.py ~/github/greenprint-notes "greenprint notes"
```

Then commit and push — and copy the new file into the served directory, or serve this
repo directory directly.

## Design rules (non-negotiable)

- Palette: `#3B4953` slate structure · `#5A7863` sage subheads · `#90AB8B` muted borders
  · `#EBF4DD` pale panels · `#E73F1E` red warning · `#FB6C00` orange key number
  · `#F9B637` amber high-yield · `#FFDD9C` peach box background.
- Colour has a job, it is not decoration. If everything is coloured, nothing is.
- Chapter first, components second: flowing prose, tables only for real comparison.
- One idea per paragraph; explain *why*, not just *what*.
- The same file prints correctly to A4 from any browser with background graphics on.

## Bailey & Love 28e — the complete series

All 92 chapters of *Bailey & Love's Short Practice of Surgery*, 28th edition, written up in book order. Related chapters are combined into one note; the appendix keeps its extended lecture-based note.

Chapters covered: **92/92** — none missing

| Chapters | Note |
|---|---|
| 1 | [The Metabolic Response to Injury](notes/metabolic-response-injury.html) |
| 2 | [Shock, Haemorrhage and Transfusion](notes/shock-haemorrhage-transfusion.html) |
| 3, 4 | [Wound Healing, Tissue Repair and Regenerative Therapy](notes/wound-healing-tissue-engineering.html) |
| 5, 6 | [Surgical Infection and Tropical Infections](notes/surgical-infection-tropical.html) |
| 7, 10 | [Basic Surgical Skills and Minimal Access Surgery](notes/basic-skills-minimal-access.html) |
| 8, 9, 11 | [Diagnostic Imaging, Endoscopy and Tissue Diagnosis](notes/imaging-endoscopy-pathology.html) |
| 12 | [Principles of Oncology](notes/principles-oncology.html) |
| 13–16 | [Audit, Evidence, Ethics, Patient Safety and Global Surgery](notes/audit-ethics-safety-global.html) |
| 17, 18 | [Paediatric and Neonatal Surgery](notes/paediatric-surgery-neonatal.html) |
| 19, 20 | [Trauma in Children and Paediatric Urology](notes/paediatric-trauma-urology.html) |
| 21, 22 | [Preoperative Assessment and Day Case Surgery](notes/preoperative-assessment-day-case.html) |
| 23 | [Anaesthesia and Pain Relief](notes/anaesthesia-pain.html) |
| 24, 25 | [Postoperative Care, Nutrition and Fluid Therapy](notes/postoperative-care-nutrition.html) |
| 26, 27 | [Severe Trauma — Systems, Primary Survey and Damage Control](notes/severe-trauma-primary-survey.html) |
| 28, 30 | [Traumatic Brain Injury and Spinal Trauma](notes/head-injury-spine-trauma.html) |
| 29, 31 | [Torso, Pelvic and Maxillofacial Trauma](notes/torso-pelvic-maxillofacial-trauma.html) |
| 32 | [Extremity Trauma and Fracture Management](notes/extremity-trauma.html) |
| 33, 34 | [Disaster and Conflict Surgery](notes/disaster-conflict-surgery.html) |
| 35–37 | [Musculoskeletal Examination, Sports Injury and the Spine](notes/msk-exam-sports-spine.html) |
| 38 | [The Upper Limb — Shoulder, Elbow, Wrist and Hand](notes/upper-limb-orthopaedics.html) |
| 39–41 | [The Hip, Knee, Foot and Ankle](notes/hip-knee-foot-ankle.html) |
| 42–44 | [Musculoskeletal Tumours, Bone Infection and Paediatric Orthopaedics](notes/msk-tumours-infection-paediatric.html) |
| 45, 46 | [Skin Lesions and Burns](notes/skin-burns.html) |
| 47 | [Plastic and Reconstructive Surgery](notes/reconstructive-plastic-surgery.html) |
| 48, 49 | [Cranial Neurosurgery and the Eye](notes/neurosurgery-eye-orbit.html) |
| 50–52 | [Cleft Lip and Palate, ENT and the Neck](notes/cleft-ent-pharynx-neck.html) |
| 53, 54 | [Oral Cavity Cancer and Salivary Gland Disease](notes/oral-cancer-salivary-glands.html) |
| 55–57 | [Thyroid, Parathyroid and Adrenal Disease](notes/thyroid-parathyroid-adrenal.html) |
| 58 | [The Breast](notes/the-breast.html) |
| 59, 60 | [Cardiac Surgery and the Thorax](notes/cardiac-surgery-thorax.html) |
| 61, 62 | [Arterial and Venous Disorders](notes/arterial-venous-disorders.html) |
| 63–65 | [The Abdomen, Hernias and the Peritoneum](notes/abdominal-exam-hernia-peritoneum.html) |
| 66 | [The Oesophagus](notes/oesophagus.html) |
| 67, 68 | [The Stomach, Duodenum and Bariatric Surgery](notes/stomach-duodenum-bariatric.html) |
| 69, 70 | [The Liver and Spleen](notes/liver-spleen.html) |
| 71, 72 | [The Gallbladder, Bile Ducts and Pancreas](notes/gallbladder-pancreas.html) |
| 73–75 | [The Small Intestine, Motility Disorders and Inflammatory Bowel Disease](notes/intestine-ibd.html) |
| 76 | [The Vermiform Appendix & Acute Appendicitis](notes/appendix-extended.html) |
| 77, 78 | [The Large Intestine and Intestinal Obstruction](notes/large-intestine-obstruction.html) |
| 79, 80 | [The Rectum and Anus](notes/rectum-anus.html) |
| 81–83 | [Urinary Symptoms, the Kidney, Ureter and Bladder](notes/urinary-tract.html) |
| 84–87 | [Prostate, Male Genitalia and Gynaecology](notes/prostate-male-gynae.html) |
| 88–92 | [Transplantation — Kidney, Liver, Pancreas, Intestine, Heart and Lung](notes/transplantation.html) |
