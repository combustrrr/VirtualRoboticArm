# Licence scope and third-party material

## Original application code and upstream source

The original Python application/integration code is released under
**GNU AGPL-3.0-only**. LICENSE contains the upstream experiment's AGPL version 3
text verbatim. The original experiment repository identifies its source under
AGPL-3.0: https://github.com/virtual-labs/exp-forward-kinematics-iitkgp/blob/main/LICENSE .
This is a copyleft source licence, not MIT. Preserve notices and provide the
corresponding source for modified network-served versions as required by AGPL.
The app provides a source/credits link. Existing upstream copyright notices
remain intact; Sarthak's notice covers only his original code/modifications.

## Assets not owned or relicensed by the project

| Paths/components | Original source/owner | Terms and action |
| --- | --- | --- |
| PUMA scene, controller, axis and transformation scripts inside `assets/models/puma560_vlab_mirror/` | IIT Kharagpur / Virtual Labs; named contributors in NOTICE | Adapted external source. Canonical upstream root has AGPL-3.0; exact old mirrored revision/content coverage remains unverified for the old mirrored revision. Not original Sarthak work. |
| Three.js r70, TrackballControls and Detector | Three.js authors | MIT upstream terms; separate vendor notice, not a new copyright claim |
| stats.js | Ricardo Cabello / stats.js authors | MIT upstream terms; preserve notices |
| Plotly.js v1.55.1 | Plotly, Inc. | MIT as stated by bundled header; preserve upstream notice |
| math.js v3.2.0 | Jos de Jong and contributors | Apache-2.0 as stated in bundled source; preserve its notices |
| Fonts/typefaces | Respective Bitstream, Gentilis, Droid and other font owners named upstream | Upstream `fonts/LICENSE` is restored verbatim. Verify each included font against that notice; do not blanket-AGPL/MIT the fonts. |
| Images, logos, screenshot depictions and other experiment content | Virtual Labs / respective creators | Experiment footer links CC BY-NC-SA 4.0; another IITKGP licence page lists CC BY-NC-SA 3.0. Exact file/version coverage needs upstream clarification. Not offered as unrestricted OSS assets. |
| MathJax loader/runtime | Upstream experiment/MathJax authors | Loader provenance and runtime terms remain separate; no ownership or blanket grant is asserted. |
| Mirror/cache archives and reports containing external imagery | Their component owners | Not relicensed by the root code licence; omit from a cleared software-only release unless terms are verified. |

Do not label the complete asset bundle MIT or claim that attribution grants
permission. Publisher sources and unresolved per-file terms are recorded in docs/PERMISSIONS.md.
No written clarification or additional permission has yet been received.
