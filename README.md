# Virtual Robotic Arm — PUMA 560 Educational Simulator

**Application code: GNU AGPL version 3. The adapted PUMA model/scene is external IIT Kharagpur / Virtual Labs work, not our original model.** Assets/fonts/vendor libraries have separate terms; see [NOTICE](NOTICE) and [LICENSES.md](LICENSES.md).

A Python/Streamlit educational simulator for exploring a six-joint PUMA 560 model.
The project integrates an externally developed IIT Kharagpur Virtual Labs /
Three.js scene with Python kinematics, interaction and visualization code.

It is not a hardware-calibrated industrial digital twin, physical robot control
system or validated replacement for industrial equipment.

## Implemented workflow

- Six joint controls, Denavit–Hartenberg forward kinematics, position/orientation
  display and numerical translational-Jacobian calculations.
- Streamlit integration with the adapted Virtual Labs / Three.js model.
- Trajectory recording, CSV export, velocity estimates and plots.
- Monte Carlo workspace samples, reachability views and a manipulability proxy.
- A weighted joint-velocity energy proxy in arbitrary units.

The Jacobian helper uses degree-based finite differences and a 3x6 translational
matrix, not a validated full six-dimensional robot dynamics model. The energy
proxy is not measured energy, electrical power, actuator torque or hardware
efficiency. No physical robot measurements, collision-safety certification,
validated inverse-kinematics controller or industrial accuracy benchmark is claimed.

## Run

Use Python 3.10+ and an isolated environment:

```sh
python -m pip install -r requirements.txt
python -m streamlit run src/streamlit_puma_interface.py
```

The historical `python main.py` convenience launcher can install missing
dependencies. Prefer explicit reviewed installation as above. Streamlit's CORS
and XSRF protections are enabled. No AI provider key or BYOK field is required.

## Attribution and rights

Sarthak Kulkarni's recorded work includes application integration, modularization,
analytics/report work and review of AI-assisted changes. The external 3D model,
JavaScript runtime and established robotics methods are not original inventions
of this project. Detailed sources and component rights are in [CREDITS.md](CREDITS.md)
and [LICENSES.md](LICENSES.md).

The model/runtime mirror remains external material. The original Virtual Labs
page links AGPL-3.0 and CC BY-NC-SA 4.0; exact per-file applicability must be checked
before redistribution. No blanket MIT licence or institutional endorsement is
asserted. The portfolio overview contains no copied model/runtime assets.

## Verification and limits

Local smoke checks cover a zero-angle forward-kinematics pose, rotation-matrix
orthogonality/determinant, numerical-Jacobian shape, zero/nonzero proxy behavior
and CSV output. Python compilation passes. These checks do not establish real
robot fidelity. The Streamlit configuration protections were restored and a
previously tracked virtual environment was removed from Git tracking.

The original report/manuscript and bibliography are academic project artifacts,
not evidence of a peer-reviewed publication or physical validation. Public
repository visibility is preserved; source/code/asset rights remain component-specific.

## Public project overview and QR card

Read the [public project overview](https://combustrrr.github.io/project-overviews/puma-560/) or use the
[QR card and downloadable summary](docs/portfolio/README.md). Source-code
visibility, application licences and third-party rights remain unchanged.

## Source licence and external ownership

Application source is [GNU AGPL version 3](LICENSE), with upstream IIT Kharagpur/Virtual Labs attribution in [NOTICE](NOTICE). The scene/model and bundled external assets are **not original work by Sarthak**. Images, fonts and vendor libraries are not relicensed by this code grant; exact older asset terms are being clarified. Read [LICENSES.md](LICENSES.md) and [permission contacts](docs/PERMISSIONS.md) before redistributing the full bundle.
