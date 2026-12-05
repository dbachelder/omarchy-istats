# iStats changelog

All notable changes to this plugin. Versions follow the `version` field in
`manifest.json`.

## 1.3.0

- AMD GPU support (`amdgpu` driver): the GPU reading and card now show
  utilisation, VRAM, temperature, clock, power and fan on AMD machines, read from
  sysfs without elevated privileges. On APUs (integrated Radeon), VRAM counts only
  the firmware carve-out, and fan and power cap show `--`. With several AMD cards,
  the one with the most VRAM is shown. Thanks @pphatdev! (#3)

## 1.2.0

- Intel GPU support (`i915` and `xe` drivers): the GPU reading and card now show
  utilisation and clock on machines without an NVIDIA card. Frequency comes from
  sysfs; utilisation comes from per-process DRM fdinfo engine busy-time, which
  needs no elevated privileges. On `xe`, which reports busy cycles rather than
  busy time, utilisation shows `--`. Thanks @aurora7795! (#1)
- The GPU clock ring scales to the GPU's own maximum frequency instead of a fixed
  3 GHz, and the MEM ring shows `--` with a "Shared memory" label for GPUs that
  report no dedicated memory. (#1)
- Fixed a `ReferenceError` when the pointer entered a bar reading, which kept the
  tooltip from updating until the pointer moved. Thanks @aurora7795! (#2)

## 1.1.0

- Clicking a reading in the bar opens the dashboard focused on that domain, with
  the domain card first and highlighted.
- CPU focus lists CPU hogs; memory focus lists memory hogs (by RSS).
- Added a dedicated DISK card with filesystem usage and read/write history.
- Added a memory history graph.
- The collector now also emits memory-sorted process data.
- The bar reading widths are pinned so changing rates no longer shift the bar.
- Bar row hit-testing uses a single area over the row mapped to the reading under
  the pointer, keeping the click and the tooltip in agreement.

## 1.0.0

- First release: network, CPU, GPU, memory and disk readings in the bar, with a
  dashboard containing CPU history, per-thread rings, top processes, GPU dials,
  memory, network, load average and uptime.
- Stdlib-only Python collector streaming one JSON frame per second.
- Theme-aware colours read from the active Omarchy theme.
