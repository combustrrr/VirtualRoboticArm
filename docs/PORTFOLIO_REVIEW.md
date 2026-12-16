# Portfolio/source review - 16 December 2026

The project is an educational simulator, not an independently hardware-validated
industrial digital twin. The adapted Virtual Labs scene, Three.js runtime and
established robotics methods are credited separately from application work.

Streamlit CORS and XSRF protections were restored. A previously tracked virtual
environment was removed from Git tracking; ignored runtime environments/secrets
were expanded. No matching common provider token, AWS access key or private-key
header was found in a targeted scan of 188 reachable historical blobs. This
does not certify all bundled legacy browser libraries or deployment settings.

The energy chart/summary now labels its values as a relative proxy rather than
measured energy or power. The algorithm is unchanged: a weighted squared-joint-
velocity indicator in arbitrary units. The 3x6 translational Jacobian uses degree-
based differences; it is not a validated full robot dynamics/torque model.

Local smoke checks passed for the zero-angle pose, rotation orthogonality and
determinant, numerical-Jacobian shape, zero/nonzero proxy output and CSV export.
Python compilation passed. These checks do not validate the WebGL scene on every
browser, actual actuator dynamics, collision safety or physical robot accuracy.

The upstream Virtual Labs page links AGPL-3.0 and CC BY-NC-SA 4.0. Exact per-file
licence applicability for the bundled mirror remains to be established. No
blanket MIT relicensing, institutional endorsement or new mirror redistribution
is claimed. The public portfolio page includes only text, source references and
an original QR card, with no copied runtime/model assets or manuscript.


## Licence follow-up - 16 December 2026

Current code licence: AGPL version 3 (application code; separate external asset terms). This supersedes the earlier no-code-licence snapshot where applicable. Contributor history, external copyright notices and permission-pending asset exclusions remain. Read LICENSE, LICENSES.md and CREDITS.md. No third-party permission is represented as granted merely by adding this licence.
