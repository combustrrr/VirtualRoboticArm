# Contributors, methods and third-party assets

Git history records Sarthak Prasad Kulkarni's implementation/integration,
modularization, analytics/report changes, and `copilot-swe-agent[bot]`
implementation/documentation commits. Actual author records are preserved.
The repository does not establish sole authorship of all included runtime code,
models, research methods or project assets.

## Adapted visual model and runtime

- [IIT Kharagpur Virtual Labs: Forward Kinematics of PUMA 560](https://mr-iitkgp.vlabs.ac.in/exp/forward-kinematics/).
- [Original simulation](https://mr-iitkgp.vlabs.ac.in/exp/forward-kinematics/simulation/forward-kinematics-of-puma-560.html).
- [Three.js](https://threejs.org/): external WebGL runtime/control utilities.
- The original experiment page links [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
  and [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
  These are recorded as publisher-linked terms, not an independent assignment
  of either licence to every mirrored file. Preserve original notices and
  establish the applicable per-file terms before reusing/redistributing.
- Bundled MathJax, Plotly, math.js and font/runtime files retain their own
  upstream copyrights and licences. Their presence is not authorship by the project.
  Browser caches/mirror metadata are not source licences.

## Established methods and bibliography

Denavit–Hartenberg transforms, numerical Jacobians, manipulability analysis and
workspace sampling are established methods. The repository's original
`references.bib` cites Richard P. Paul, Bruce Shimano and Gordon E. Mayer (1981),
and John J. Craig's *Introduction to Robotics: Mechanics and Control* (2005).
Retain that bibliography as background; it does not prove physical calibration.

## Application libraries

[Streamlit](https://docs.streamlit.io/), [NumPy](https://numpy.org/),
[Plotly](https://plotly.com/python/) and the additional declared scientific/
visualization dependencies remain the work of their creators. PyBullet and
other declared legacy packages are not proof that the current app performs
validated rigid-body dynamics.

The project's own application integration and educational visualizations are
distinct from those external components. The portfolio page republishes only
a text summary, credits and original QR card, not the Virtual Labs mirror or
the academic manuscript.

## Named upstream creators and current code licence

The adapted visual model is **not Sarthak's original work**. The canonical experiment credits Prof. C S Kumar, Ujjal Dey, Pabitra Kumar Jana and Aditya Kameswara Rao Nandula. Its source repository is [virtual-labs/exp-forward-kinematics-iitkgp](https://github.com/virtual-labs/exp-forward-kinematics-iitkgp), whose root licence is AGPL-3.0. The original application code now uses AGPL version 3; assets/fonts/vendor libraries keep separate terms. See NOTICE, LICENSES.md and docs/PERMISSIONS.md.
