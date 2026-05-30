# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Multivox is a C codebase for driving physical volumetric LED displays — LED panels mounted on a motor, spinning at several hundred RPM. Two hardware configurations are supported: **Vortex** (panels back-to-back, horizontal scan) and **Rotovox** (panels side-by-side, vertical scan). A software simulator (`virtex`) renders the same voxel buffer in an X11/OpenGL window, making development possible without hardware.

## Build Commands

```bash
mkdir build && cd build
cmake -DMULTIVOX_GADGET=vortex ..   # or rotovox
cmake --build .
```

To install everything to `~/Multivox/`:
```bash
make install
```

There is no test suite. Validation is done by running the simulator (`virtex`) or hardware.

## Running

Start the driver (or simulator) first — all toys depend on the shared memory buffer it creates:

```bash
sudo ./vortex        # hardware driver (requires root for GPIO)
./virtex             # software simulator (X11 window)
./virtex -g l -s 128 -w 1280 1280 -b 3   # idealised linear geometry
```

Then run any toy in a separate terminal:
```bash
./tesseract
./viewer ~/Multivox/models/*.obj
```

## Architecture

The system is split into two roles that communicate via POSIX shared memory (`/vortex_double_buffer`):

**Display side** (`src/driver/vortex.c` or `src/simulator/virtex.c + sim.c`):
- Creates and owns the shared memory segment (`voxel_double_buffer_t`)
- The hardware driver reads the voxel buffer and clocks pixel data out to the HUB75 LED panels via memory-mapped GPIO, in sync with the rotation sensor
- The simulator reads the same buffer and renders it as a 3D OpenGL scene

**Client side** (toys, multivox — everything that renders content):
- Opens the existing shared memory segment via `voxel_buffer_map()` in `src/platform/voxel.c`
- Gets the back buffer, clears it, renders into it, calls `voxel_buffer_swap()`
- Runs at ~20–30 fps; the driver/simulator runs much faster and reads whichever page is current

Every toy follows this pattern (see `src/toys/tesseract.c:76`):
```c
voxel_buffer_map();
input_set_nonblocking();
for (int ch = 0; ch != 27; ch = getchar()) {
    pixel_t* volume = voxel_buffer_get(VOXEL_BUFFER_BACK);
    voxel_buffer_clear(volume);
    // render into volume[]
    voxel_buffer_swap();
}
voxel_buffer_unmap();
```

## Key Subsystems

**`src/platform/`** — static library linked by all clients:
- `voxel.h/c` — shared memory attachment, `VOXEL_INDEX(x,y,z)` macro, `pixel_t` type
- `graphics.h/c` — software rasterizer: `graphics_draw_line()`, `graphics_draw_triangle()`
- `input.h/c` — non-blocking keyboard + bluetooth gamepad (Xbox layout)
- `mathc.h/c` — vector/matrix math; `rammel.h` — `count_of()`, `clamp()`, `min()`, `max()`
- `model.h/c` — OBJ file loader; `image.h/c` — PNG loader (via `stb_image.h`)

**`src/driver/gadgets/`** — hardware configuration headers. Selected at cmake time:
- `gadget_vortex.h` — Vortex: horizontal panels, shift-register addressing, `VOXELS_X/Y/Z = 128/128/64`
- `gadget_rotovox.h` — Rotovox: vertical panels, ABCDE direct addressing
- The chosen file is copied to `build/generated/gadget.h` at configure time

**`src/multivox/`** — the launcher ("fantasy console"):
- Manages a carousel of `.mct` cart files from `~/Multivox/carts/`
- Launches toys as child processes via `fork()`/`execvpe()`, pauses/resumes them with `SIGSTOP`/`SIGCONT`
- On pause, captures a voxel snapshot as the cart's preview thumbnail

**`src/simulator/`** — GLSL shaders (`volume_vert.glsl`, `volume_frag.glsl`) are converted to C string headers at build time via `glsl.cmake`. The simulator uses OpenGL ES 3 + EGL + X11. The simulator has a static assert requiring RGB332 pixel format and z-stride of 1.

## Pixel Format and Voxel Layout

Default pixel type is `uint8_t` RGB332 (3R+3G+2B bits). Define `HIGH_COLOUR` to switch to `uint16_t` RGB565.

The voxel volume is a flat array. The default index scheme is:
```c
VOXEL_INDEX(x,y,z) = x*VOXEL_X_STRIDE + y*VOXEL_Y_STRIDE + z*VOXEL_Z_STRIDE
```
Two alternative layouts can be selected via compile-time defines: `VOXEL_INDEX_SPLIT` (interleaved half-volumes) and `VOXEL_INDEX_MORTON` (Z-order / Morton curve). The `voxel_in_cylinder()` helper checks whether an (x,y) coordinate falls within the cylindrical display volume.

## .mct Cart File Format

Plain text, key=value pairs:
```
colour=#00EFFF
command=/home/pi/Multivox/bin/tesseract
arguments=
```

## Python Utilities (`python/`)

Standalone scripts, not part of the CMake build:
- `calibration.py`, `grid.py`, `colourwheel.py` — pattern generators for hardware calibration
- `obj2c.py` — embeds `.obj` models as C header files
- `vortexstream.py` / `pointvision.py` — stream point clouds from a PC over wifi to the device
