# Fast IC Socket — Open IC Test Socket CAD & Engineering Tools

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25623467.svg)](https://doi.org/10.5281/zenodo.25623467) [![PyPI](https://img.shields.io/pypi/v/ic-test-socket-engineering-tools.svg)](https://pypi.org/project/ic-test-socket-engineering-tools/) [![awesome-kicad](https://img.shields.io/badge/awesome--kicad-merged-brightgreen)](https://github.com/joanbono/awesome-kicad/pull/71)

Custom CNC-machined IC test sockets, burn-in/HTOL sockets, room-temperature open/short continuity fixtures, and 4-wire Kelvin power sockets (`BGA`, `FCBGA`, `QFN`, `DFN`, `WSON`, `WLCSP`, `LGA`, `SOIC`, `TSSOP`, `QFP`, `TO-247-4L Kelvin`, `TOLL-8L`, `D2PAK-7L`, `LFPAK56`) — **Bao'an District, Shenzhen, Guangdong, China**.

## Open-Source Repositories & Permanent Archives (No Login Required)

- **KiCad 8/9/10 IC Test Socket Keep-Out Footprints, 3D STEP & 1-Click PCM Repository (MIT, `v1.1.0`)**
  - Repo: [kicad-ic-test-socket-footprints](https://github.com/uu0913199-dot/kicad-ic-test-socket-footprints) · Release: [v1.1.0](https://github.com/uu0913199-dot/kicad-ic-test-socket-footprints/releases/tag/v1.1.0) (`54` `.kicad_mod` keep-outs + `4× NPTH` mounting holes + `54` bundled `.step` solids + 1-click KiCad PCM `repository.json`)
- **54-Package 3D STEP (AP214) & 2D AutoCAD R12 DXF Keep-Out Library (MIT)** — listed in [`joanbono/awesome-kicad`](https://github.com/joanbono/awesome-kicad) (`#71` merged)
  - Repo: [ic-test-socket-3d-step-library](https://github.com/uu0913199-dot/ic-test-socket-3d-step-library) · Release: [v1.0.0](https://github.com/uu0913199-dot/ic-test-socket-3d-step-library/releases/tag/v1.0.0) (`QFN-32` 3-Plate CNC Sample ZIP + Blank 2-Page FAI Checklist PDF + Capability PDF)
  - CERN Zenodo Archive (`v1.1.0`, permanent DOI — 3 MIT ZIPs: 54 STEP/DXF + 54 KiCad 8/9/10 + 6 Python CLIs): [10.5281/zenodo.25623467](https://doi.org/10.5281/zenodo.25623467) · Concept DOI: [10.5281/zenodo.25455168](https://doi.org/10.5281/zenodo.25455168)
  - Internet Archive Mirror (`archive.org`): [fast-ic-socket-54pkg-cad-dataset-v1.0.0](https://archive.org/details/fast-ic-socket-54pkg-cad-dataset-v1.0.0)
- **Zero-Dependency Python CLI Calculators (MIT, PyPI `v1.6.0`, 7 CLIs)**
  - Install: `pip install ic-test-socket-engineering-tools` (`socket-force-estimator`, `fcbga-warpage-calc`, `pcb-keepout-rfq`, `soic-cavity-matcher`, `burnin-polymer-selector`, `kelvin-creepage-sizer`, `rf-socket-bandwidth-calc`)
  - PyPI: [ic-test-socket-engineering-tools](https://pypi.org/project/ic-test-socket-engineering-tools/) · Repo: [ic-test-socket-engineering-tools](https://github.com/uu0913199-dot/ic-test-socket-engineering-tools) · Release: [v1.6.0](https://github.com/uu0913199-dot/ic-test-socket-engineering-tools/releases/tag/v1.6.0)

## Interactive Web Tools & Video Walkthroughs

- **Interactive 3D Orbit Viewer & 54-Package CAD Library**: https://fasticsocket.com/footprints
- **Online Calculators (Keep-Out, Force, RF Bandwidth, Kelvin Creepage, Warpage)**: https://fasticsocket.com/specs
- **Product Lines**: [HTOL & Burn-In](https://fasticsocket.com/products/burn-in-test-sockets) · [AI IC Open/Short](https://fasticsocket.com/products/ai-ic-os-sockets) · [High-Voltage / Kelvin Power](https://fasticsocket.com/products/high-voltage-high-current-test-sockets) · [Continuity & Programming](https://fasticsocket.com/products/continuity-programming-sockets) · [Drop-In Second-Source](https://fasticsocket.com/second-source) · [Industry Applications](https://fasticsocket.com/applications)
- **YouTube Walkthroughs (`@Fasticsocket`)**:
  1. [QFN-32 3-Plate CNC Stack-Up (0:54)](https://youtu.be/OJKU91BA8is) · [Short](https://youtube.com/shorts/vhjLvScmMeU)
  2. [TO-247-4L Kelvin SiC MOSFET Socket (0:42)](https://youtu.be/oa2m_OZyeuM) · [Short](https://youtube.com/shorts/HryfVlocNpI)
  3. [FCBGA-1760 Warpage & Backing Stiffener (0:42)](https://youtu.be/bmGZjldjSMQ) · [Short](https://youtube.com/shorts/JoKFRsQ4lmA)
  4. [SOIC (150/208/300 mil) vs. TSSOP Nest Comparison (0:37)](https://youtu.be/tz2I9HQ4uKE) · [Short](https://youtube.com/shorts/WSPAn4RyM-w)
  5. [WSON vs. DFN vs. QFN Cavity Fit Short (0:37)](https://youtube.com/shorts/azFSzBKUjEE)
  6. [Stop Bending Gull-Wing IC Leads Short (0:37)](https://youtube.com/shorts/G2I0f0Ezgnc)
  7. [TO-247-3L vs. TO-247-4L Kelvin Short (0:37)](https://youtube.com/shorts/zc86VzN5YGk)
  8. [PEEK vs. Torlon vs. Ultem Burn-In Short (0:38)](https://youtube.com/shorts/7QXrqeWCRwQ)
  9. [TOLL-8L vs. D2PAK-7L vs. LFPAK56 SMD Power Short (0:37)](https://youtube.com/shorts/kB4iXiEx77s)
  10. [QFN vs. LGA vs. WLCSP Leadless Checks Short (0:37)](https://youtube.com/shorts/M3AAj7y7FVE)
  11. [Drop-In Second-Source vs. PCB Respin Short (0:37)](https://youtube.com/shorts/rL-1MhpHezE)
  12. [Ceramic CLCC/PLCC & SiP/MCM Test Sockets Short (0:37)](https://youtube.com/shorts/fXSEwPlHYow)

## Technical Articles, Launches & Community Links

- **Engineering Blogs**: [Hashnode (21 guides)](https://fasticsocket.hashnode.dev) · [Dev.to (35 posts)](https://dev.to/fasticsocket) · [Medium (6 stories)](https://medium.com/@fasticsocket-eng)
- **Launches & Hardware Hubs**: [Hackster.io Project Showcase](https://www.hackster.io/fasticsocket/open-54-package-ic-test-socket-3d-step-2d-dxf-cad-library-91d3a7) · [Peerlist (3 projects)](https://peerlist.io/fasticsocket) · [Product Hunt Launch](https://www.producthunt.com/products/fast-ic-socket-open-cad?launch=fast-ic-socket-open-cad)
- **Engineering Forum Threads**: [KiCad.info Forum (3D Models)](https://forum.kicad.info/t/open-mit-library-54-parametric-ic-test-socket-3d-step-ap214-dxf-keep-out-models/72936) · [EEVblog PCB/EDA/CAD](https://www.eevblog.com/forum/eda/open-3d-stepdxf-keep-out-library-(54-ic-test-socket-packages)-sanitized-qfn-3/)

## Contact
- Engineering / POD Keep-Out Review: `sales@fasticsocket.com`
- Mutual NDA Template: https://fasticsocket.com/api/public/mnda
