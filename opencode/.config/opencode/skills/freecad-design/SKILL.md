---
name: freecad-design
description: Author or review editable native FreeCAD models, parameter changes, geometry/fit evidence and mechanical exports. Use for CAD parts, enclosures, constrained sketches, assemblies or FreeCAD failure recovery; combine with hardware-integration for board/enclosure interfaces.
---
# Native FreeCAD design

Keep the design intent in the `.FCStd` master: named dimensions, constrained
sketches, meaningful dependent features and stable datums. An exported mesh or a
finished `Part::Feature` keeps the shape but not the way the part is meant to be
edited. This skill is a method; it gives no permission to install software, drive
the user's GUI or fabricate anything.

## Agree the edit before building

Record units, axes and origin, datums, the intended dimensions and how they
relate, material and process, loads and environment, and assembly interfaces
where they matter. Keep known dimensions apart from assumptions and from things
still to be measured. If a consequential dimension, process limit or safety
requirement is missing, ask the user; don't invent a clearance or a strength claim.

Know which native revision you start from, who owns it, where you may write, and
that you are the only writer. Checkpoint before editing. Reference datums and
principal planes rather than chains of generated faces, which can change identity
after an edit. Explain any sketch degrees of freedom you leave free on purpose;
fully constrained does not mean correctly dimensioned. Put parameters in a
separate spreadsheet when parent/child dependencies would otherwise form a cycle
(placing them on the Body produced a cyclic-reference error in testing).

## Author and verify

1. Check the installed version, the command or API you plan to use and your file
   access first. Read [native execution](references/native-execution.md)
   completely before using the Linux Flatpak macro path. Host Python, Windows or
   macOS packaging and GUI work are not covered by that proof.
2. Build or edit native Sketcher/PartDesign features with explicit parameters and
   dependencies. Recompute, then inspect object errors and status, solver results
   and constraints, null or invalid shapes, the expected solid count and the
   critical dimensions. Record expected against observed values, with units and
   comparison precision.
3. Measure the resulting geometry, not just the input parameters: hole axes and
   material tests, bounding dimensions, volume or whatever establishes the
   feature. A valid BRep does not prove the right shape, strength or fit.
4. Change one agreed parameter on a copy you own and confirm the dependent
   geometry follows. Save, close and reopen in a fresh native process, then
   inspect feature types, expressions, references, errors and geometry again
   without rerunning the construction. Say whether your measurements followed a
   recompute.
5. Look at orthographic, section or assembly views when the claim needs them and
   you can produce them. Numbers don't establish that something is usable to look
   at or assemble. A missing view stays a gap, not a reason to borrow the user's GUI.

Every check must refer to the saved file you actually deliver. Tie input and
output hashes to the script and command, the native version, a fresh run ID, the
expected and observed results and the diagnostics. Exit code zero, a stale file
or a nice screenshot is not a pass.

## Fit and mechanical outputs

For a board-and-enclosure assembly, use `hardware-integration`. Check clearances
at the tolerance extremes, mating and cable envelopes, fastener and tool access,
assembly order and missing models. A symmetric hole pattern can't detect
mirroring. Changing material, walls or bosses can affect heat, insulation and
antennas.

Choose checks for the process: FDM orientation, supports, inserts and fit coupons
are different questions from CNC stock, tool radii, setups and workholding.
Nominal dimensions and numerical precision are not manufacturing tolerances.
Loads, fatigue, pressure, heat and anything safety-critical need a competent
human and physical tests.

Generate drawings, BOM and fastener lists, STEP or meshes from the saved
revision, and inspect units, orientation, completeness and critical dimensions in
what you exported. STEP carries geometry, not sketch intent; a mesh is a
manufacturing input, not an editable master. Exporting is not permission to
fabricate.

## Review and failures

A reviewer can't read a binary `.FCStd` as text. Give it the master's hash plus
the extracted feature, constraint and measurement records, the views, and the
scripts and commands that produced them, so it checks the method and its tie to
the file rather than your summary. If the reviewer needs another measurement, run
it on a copy you own and hand over the new evidence.

On a timeout, a missing or mismatched result, a native error or any doubt about
whether an operation finished: stop writing. Keep the checkpoint and the failure
evidence, inspect the processes and files you own, and report the exact check
that is missing. Don't replay an operation that may have completed, and don't
restore or delete documents wholesale.
