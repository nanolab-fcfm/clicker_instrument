# Hardware

## Interactive 3D model

Drag to rotate, scroll to zoom, right-drag to pan. This model is exported
directly from the KiCad board (`hw/clicker.kicad_pcb`) with `kicad-cli`.

<model-viewer
  src="../assets/3d/clicker.glb"
  alt="Interactive 3D model of the Clicker PCB wired to the MHP30 hotplate"
  camera-controls
  camera-orbit="-25deg 58deg 100%"
  auto-rotate
  touch-action="pan-y"
  environment-image="neutral"
  tone-mapping="neutral"
  exposure="0.95"
  shadow-intensity="1"
  shadow-softness="0.8"
  style="width: 100%; height: 520px; border-radius: 8px; background: radial-gradient(circle at 50% 35%, #2b313a 0%, #14161a 100%);">
</model-viewer>

!!! note "About the model"
    The board is shown fully assembled, with the **Wemos D1 mini** (ESP8266) plugged in
    and the **Miniware MHP30** hotplate it controls wired to `J101`: button A, ground and button B.
    The module models live in `hw/3d/` and are assigned to the custom
    footprints, so they also appear in KiCad's own 3D viewer. They are generated
    by [`tools/module_models.py`](https://github.com/nanolab-fcfm/temperature_sensor/blob/main/tools/module_models.py) in the Temperature Sensor repository, from the manufacturers' published layouts and KiCad's component
    library. The D1 mini is drawn as the common version with a
    shielded ESP-12F module on top and the USB-C port underneath, plugged into female sockets.
    The MHP30 follows the dimensions in its manual and product photos. As on the lab's
    unit, the metal grille at the back is removed and the button wires go in through that opening.
    The USB-C cable that powers it is shown cut short.

    Regenerate the viewer file after a board change with KiCad 10 (which keeps the
    component colours; `kicad-cli` is inside the KiCad application on macOS):

    ```bash
    kicad-cli pcb export glb -f --subst-models --include-tracks --include-zones \
      -D KICAD9_3DMODEL_DIR=/path/to/kicad/3dmodels \
      -o docs/assets/3d/clicker.glb hw/clicker.kicad_pcb
    ```

## PCB Design

The Clicker is built on a custom KiCad PCB that interfaces an ESP8266 microcontroller with the actuators that press the MHP30's two buttons (A and B). The board uses a front/back copper stack (see the Gerbers below).

### PCB Files

All KiCad project files are located in the `hw/` directory:
- **clicker.kicad_sch**: Schematic diagram defining all electrical connections
- **clicker.kicad_pcb**: PCB layout with component placement and routing
- **clicker.kicad_pro**: KiCad project configuration

### Fabrication

Ready-to-manufacture Gerber files are in `hw/fab/`:
- **clicker-F_Cu.gbr**: Front copper layer
- **clicker-B_Cu.gbr**: Back copper layer
- **clicker-Edge_Cuts.gbr**: PCB outline
- **clicker-PTH.drl** / **clicker-NPTH.drl**: Plated and non-plated drill files
- **clicker-job.gbrjob**: Gerber job file with manufacturing notes

### Components

The custom symbol/footprint library (`hw/nanolab_hw_library.kicad_sym` and
`hw/nanolab_hw_library.pretty/`) defines the parts used on the board:

- **ESP** — the ESP8266 microcontroller module that runs the firmware and drives
  the two button outputs on **D1 (GPIO5)** and **D2 (GPIO4)**.
- **Temperature_module** — footprint for the temperature module.

!!! note
    For the authoritative component list and connections, open
    `hw/clicker.kicad_sch` in [KiCad](https://www.kicad.org/). The firmware pin
    assignment is documented on the [Firmware](firmware.md) page.

### Ordering the board

Upload the contents of `hw/fab/` to a PCB fab service (JLCPCB, OSH Park, …),
including the drill files (`*.drl`) for accurate hole drilling.
