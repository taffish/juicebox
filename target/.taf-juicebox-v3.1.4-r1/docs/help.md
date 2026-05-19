taf-juicebox 3.1.4-r1

TAFFISH wrapper for Juicebox GUI, an interactive viewer for Hi-C contact maps,
.hic files, 1D/2D tracks, and Juicebox assembly review.

GUI mode:
  TAFFISH_CONTAINER_BACKEND=docker \
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
  taf-juicebox juicebox-gui

Then open:
  http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale

Usage:
  taf-juicebox [TAF-APP-OPTION]
  taf-juicebox juicebox-gui [GUI-OPTIONS] [-- JUICEBOX-ARGS...]
  taf-juicebox juicebox [JUICEBOX-ARGS...]
  taf-juicebox -- [JUICEBOX-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Recommended forms:
  taf-juicebox juicebox-gui --help
  taf-juicebox juicebox --version
  taf-juicebox -- --help

Docker and Podman port mapping:
  TAFFISH_CONTAINER_BACKEND=docker \
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
  taf-juicebox juicebox-gui

  TAFFISH_CONTAINER_BACKEND=podman \
  TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
  taf-juicebox juicebox-gui

Alternate host port:
  TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5801" \
  taf-juicebox juicebox-gui --host-port 5802

Remote server over SSH:
  On the server, run Juicebox with a localhost port mapping.
  From your laptop, tunnel the port:
    ssh -L 5801:127.0.0.1:5801 user@server
  Then open the same 127.0.0.1 URL in your local browser.

Common GUI options:
  --port PORT        noVNC HTTP listen port inside the container
  --host-port PORT   host port shown in the printed URL
  --geometry WxH     virtual screen size, for example 1440x900
  --java-xmx SIZE    Java maximum heap size, for example 4g
  --password PASS    require a VNC password
  --no-password      run without a VNC password, the default

Direct Java launcher:
  taf-juicebox juicebox --version

The direct launcher requires an X display. For normal TAFFISH use, prefer the
juicebox-gui helper because it creates Xvfb, x11vnc, and noVNC for you.

Notes:
  - This app packages the official JuiceboxGUI v3.1.4 juicebox.jar.
  - It is the desktop GUI/viewer, not the Juicer Tools command-line app.
    Use taf-juicer for juicer_tools pre, dump, validate, addNorm, and related
    CLI operations.
  - The helper prints the exact browser URL at startup.
  - The example binds the host port to 127.0.0.1. On shared machines, keep this
    local binding unless you have explicit access control.
  - Apptainer GUI/noVNC use is site-dependent because port, network, and X/VNC
    behavior vary across clusters.

Container:
  image: ghcr.io/taffish/juicebox:3.1.4-r1
  supported backends: apptainer, podman, docker
  supported native platforms: linux/amd64, linux/arm64

Upstream:
  project: Juicebox GUI
  homepage: https://aidenlab.org/juicebox/
  source:   https://github.com/aidenlab/JuiceboxGUI
  release:  https://github.com/aidenlab/JuiceboxGUI/releases/tag/v3.1.4
  download: https://github.com/aidenlab/JuiceboxGUI/releases/download/v3.1.4/juicebox.jar
  license: MIT
  citation: Durand et al. 2016
  doi: 10.1016/j.cels.2015.07.012
  pmid: 27467250
