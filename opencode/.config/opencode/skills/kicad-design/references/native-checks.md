# Initial native path: closed KiCad files and CLI checks

This path was proven with the Fedora KiCad 10.0.8-1.fc44 CLI: native file edits with
local symbol and footprint copies, then a positive case, a copy with one wire removed
and a restored copy, each producing native netlist, ERC and DRC/parity evidence.
SVG and Gerber output was checked structurally, not by eye or in CAM. GUI use, IPC
and electrical function were not exercised.

## Before running native commands

Resolve version/help, closed document ownership, the executable and the output
paths you own first. Check installed library provenance and copy only the
dependencies the task needs, not a user's whole library.

Use a clean per-process environment with task-owned HOME, TMPDIR, XDG config/data/cache
and `KICAD_CONFIG_HOME`, `KICAD_CACHE_HOME`, `KICAD_DOCUMENTS_HOME`. The tested launcher
used `env -i`, explicit PATH/locale, no display/bus environment and a foreground
60-second deadline with a 5-second kill bound. That protects settings from accidental
writes; it is not an OS sandbox. Do not edit global library tables or install tools
to satisfy a check. Commands write reports/exports even when native design files
are unchanged; their output roots also need authority.

## Check the loaded native semantics

These forms assume the owned working copy contains `proof.kicad_sch`,
`proof.kicad_pcb`, its project and local library tables; `$out` is an owned existing
output directory. Names are illustrative, not an executable portable fixture.
After the scoped environment above is established, the tested checks use:

```sh
kicad-cli sch export netlist --format kicadxml --output "$out/netlist.xml" proof.kicad_sch
kicad-cli sch erc --format json --severity-all --exit-code-violations \
  --output "$out/erc.json" proof.kicad_sch
kicad-cli pcb drc --format json --severity-all --schematic-parity \
  --exit-code-violations --output "$out/drc.json" proof.kicad_pcb
```

Compare XML net-to-numbered-pin membership against the requirements, not only a
count of connected pins. Inspect ERC sheets/violations and DRC violations,
unconnected items, schematic parity and ignored checks. With these violation flags,
the broken copy exited 5; positive/restored cases exited 0. Read the reports as well:
failure diagnostics, missing or stale outputs and parser errors are not clean checks.

Record input/output hashes and commands for each stage separately. Keep the native
broken schematic/report before restoring only the deliberate change on its copy.
Prove the original stayed unchanged and the restored map meets requirements again.
Rules may ignore categories by default; retain and assess those categories rather
than interpreting empty reported arrays as a universal pass.

Use native schematic/board SVG or other supported views to inspect saved content.
Record exports and visually inspect them when visual acceptance is required; parsed
nonempty SVG is only structural evidence. DRC zone refill is a separate effect:
[`--refill-zones`](https://docs.kicad.org/10.0/en/cli/cli.html#pcb_drc) updates fills
for checking, while `--save-board` additionally writes the board. Do not infer an
inspection command is read-only or add that save flag without write authority.

## Version boundary

The [stable API status](https://dev-docs.kicad.org/en/apis-and-binding/ipc-api/for-addon-developers/)
limits 9/10 IPC to a running PCB Editor; it does not provide schematic/headless IPC
or exports. [Legacy SWIG](https://dev-docs.kicad.org/en/apis-and-binding/pcbnew/)
is board-only and planned for removal in 11. Direct native-file edits need native
reloading/rendering/netlist checks, not a claimed stable schematic editing API.
Generators are optional future choices only after round-trip/connectivity proof;
repeated pin names and preservation of native edits are known fidelity risks.
