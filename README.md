# taf-juicebox

TAFFISH wrapper for [Juicebox GUI](https://github.com/aidenlab/JuiceboxGUI),
the desktop viewer for interactive Hi-C contact map visualization, `.hic`
files, 1D/2D tracks, and Juicebox assembly review.

This app packages the official `juicebox.jar` asset from the
`aidenlab/JuiceboxGUI` `v3.1.4` release and exposes it through a
browser-accessible noVNC session. It is intentionally separate from
`taf-juicer`, which packages the Juicer Tools command-line jar.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install juicebox
```

Install the exact release:

```sh
taf install juicebox 3.1.4-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-juicebox --help
```

Show the TAFFISH package version:

```sh
taf-juicebox --version
```

Start Juicebox GUI through Docker and noVNC:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-juicebox juicebox-gui
```

Then open:

```text
http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale
```

The helper prints this URL at startup, plus an SSH tunnel example for remote
servers.

Podman uses the same idea with the Podman run-args variable:

```sh
TAFFISH_CONTAINER_BACKEND=podman \
TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-juicebox juicebox-gui
```

Use another host port if `5801` is already occupied:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5801" \
taf-juicebox juicebox-gui --host-port 5802
```

For a remote server:

```sh
ssh -L 5801:127.0.0.1:5801 user@server
```

Then open the same localhost URL in your local browser.

## GUI Options

The GUI helper creates an Xvfb display, starts Openbox and x11vnc, exposes it
through noVNC, then launches Juicebox.

Useful options:

```sh
taf-juicebox juicebox-gui --help
taf-juicebox juicebox-gui --geometry 1440x900
taf-juicebox juicebox-gui --java-xmx 4g
taf-juicebox juicebox-gui --password 'choose-a-password'
```

Pass extra arguments to the Juicebox jar after `--`:

```sh
taf-juicebox juicebox-gui --java-xmx 4g -- path/to/sample.hic
```

The direct Java launcher is also available:

```sh
taf-juicebox juicebox --version
taf-juicebox -- --help
```

The direct launcher requires an existing X display. For normal TAFFISH use,
`taf-juicebox juicebox-gui` is the recommended entry point.

## Package

```text
name: juicebox
command: taf-juicebox
version: 3.1.4-r1
kind: tool
image: ghcr.io/taffish/juicebox:3.1.4-r1
upstream: JuiceboxGUI v3.1.4
runtime version: Juicebox GUI 3.1.4
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the official `juicebox.jar`, verifies its SHA-256
checksum, installs OpenJDK 17 and the GUI/noVNC runtime, and provides:

```text
juicebox
juicebox-gui
java
Xvfb
openbox
x11vnc
websockify/noVNC
```

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

The `<taf-app:...>` entry embeds `--init` for Docker and Podman so long-running
GUI sessions receive signals and clean up child processes more reliably.

## Security And Ports

The documented examples bind the host port to `127.0.0.1`, not all network
interfaces. This is the safest default for local work and SSH tunneling.

By default the VNC session has no password because it is expected to be exposed
only on localhost. On shared machines or exposed network paths, use:

```sh
taf-juicebox juicebox-gui --password 'choose-a-password'
```

noVNC is served over plain HTTP inside the container. If a site needs TLS,
authentication, or external network exposure, put those controls outside the
container at the site level.

## Boundaries

This app packages the Juicebox desktop GUI. It does not package Juicer Tools
CLI operations such as `pre`, `dump`, `validate`, `addNorm`, `pearsons`, or
`hiccups`; use `taf-juicer` for those.

It also does not package the older Juicer FASTQ-to-`.hic` pipeline, reference
downloads, BWA indexes, schedulers, or cloud/HPC launch logic. Those should be
handled as separate TAFFISH tools or flows.

Apptainer support for GUI/noVNC sessions is site-dependent. The image contains
the needed programs, but port exposure and network policy vary across clusters.

## Smoke

The TAFFISH metadata declares Docker smoke checks that verify:

```text
exist: juicebox, juicebox-gui, java, Xvfb, x11vnc, websockify, openbox, curl, unzip
test:  Juicebox launcher reports version 3.1.4
test:  the jar manifest points to juicebox.MainWindow
test:  launcher and GUI helper help are available
test:  direct launcher gives a clear message when no X display exists
test:  juicebox-gui starts Xvfb, x11vnc, noVNC, and the Juicebox process
test:  noVNC vnc.html is reachable inside the container
test:  the user-facing localhost URL is printed
```

These checks validate the packaged jar, Java runtime, GUI helper, and browser
access path. They do not replace manual visual inspection with real `.hic`
datasets.

## Upstream

```text
project: Juicebox GUI
homepage: https://aidenlab.org/juicebox/
source:   https://github.com/aidenlab/JuiceboxGUI
release:  https://github.com/aidenlab/JuiceboxGUI/releases/tag/v3.1.4
download: https://github.com/aidenlab/JuiceboxGUI/releases/download/v3.1.4/juicebox.jar
license:  MIT
citation: Durand et al. 2016, Juicebox Provides a Visualization System for Hi-C Contact Maps with Unlimited Zoom
doi:      10.1016/j.cels.2015.07.012
pmid:     27467250
```
