---
name: kicad-design
description: Author or review native KiCad schematics, PCBs, exact-part evidence, pin/pad mapping, native checks and manufacturing candidates. Use for circuit design, power budgets, component selection, PCB layout or ERC/DRC/connectivity failures; combine with hardware-integration for enclosure interfaces.
---
# Native KiCad design

Keep the native project, schematic, PCB, rules and the local libraries they need
as the master. A generated netlist, a successful export or a clean DRC does not
prove the circuit works. This skill is a method; it gives no permission to
install software, order parts, flash or apply power.

## Requirements and exact parts

Record supply range and transients, available fault energy, load, current and
power budgets, logic levels, interfaces, environment, temperature, dimensions and
test access. Keep requirements apart from assumptions. If a consequential rating,
datasheet or product constraint is missing, ask the user before making design
claims.

For each part that matters, keep the manufacturer, exact MPN and package, the
datasheet revision and the page or table a fact came from. Check operating
against absolute-maximum ratings, power and thermal estimates, startup and fault
paths, required passives and layout guidance. Review symbol pin number → package
lead → footprint pad, including exposed pads, repeated pin names, polarity and
which side a connector is viewed from. Don't take a pinout or footprint from
memory or from a similar part. Recheck lifecycle, availability and substitutes
when sourcing, not from an old search.

Keep libraries and models project-local and versioned, with provenance and
licence where needed. A generic installed resistor footprint is fine for a
connectivity fixture; it is not evidence for a specific purchased part. Library
mismatch warnings can change what a pin means, so don't waive them as cosmetic.

## Author and verify

Read [native checks](references/native-checks.md) completely before using the
closed-file and CLI path. In stable KiCad 9 and 10 the IPC API only serves the
running PCB editor: no schematic editing and nothing headless. The legacy SWIG
`pcbnew` binding is not a basis for new work. Don't adopt a generator or bridge
without proving it first.

1. Be the only writer. Record source hashes, work on copies you own with
   checkpoints, and keep local dependencies with them. Never edit a saved file
   behind an unsaved GUI document, and review direct edits to native files.
2. Load the files natively and export a native netlist. Compare net names and pin
   numbers against an explicit expected map, including pins and nets that are
   meant to be isolated. Drawn wires, labels and a generator's success message
   are not connectivity proof.
3. Read the ERC, DRC and schematic-parity reports with errors, warnings,
   exclusions and ignored rules kept in. Check unconnected items and zone fills
   on the board. Never weaken a rule to reach zero; explain each exception you keep.
4. Review the layout against the stackup, placement, decoupling, return paths,
   plane splits, spacing, thermal and fault assumptions, test points and
   connector orientation. Decide SI, PI and EMC work from the real edge rates,
   currents, geometry and environment; a heuristic score or a DRC pass
   establishes none of them.
5. Save, reload, and tie checks, views and exports to the delivered revision and
   its libraries. To prove a check works, break one connection in a copy, show
   that the map comparison rejects it, then restore and recheck. ERC doesn't
   catch every broken wire, which is why the expected-map comparison is its own
   check.

After a timeout, an inconsistent response or a missing output, keep the
diagnostics and inspect your own state before changing anything else. Don't
replay an operation that may have run, and don't overwrite the checkpoint.

## Review, release candidate and physical limits

Give a reviewer the native files and hashes, library versions, datasheets, native
netlists, reports, views and the commands that produced them, so it checks the
method and its tie to the files rather than your summary.

For board and enclosure interfaces, load `hardware-integration`. Moving a
connector can invalidate routing, return paths, mating access, enclosure fit and
firmware pin assumptions.

Generate the BOM, placement list (CPL), Gerber and drill files, assembly drawings
and STEP from one saved revision and variant. Inspect the real layers, drill
maps, units, polarity, rotations and completeness in a viewer before calling the
package inspected, and apply the chosen fabricator's DFM, DFA and stackup limits.
Generating files is neither a complete manufacturing package nor permission to
upload.

Prepare a bring-up plan specific to the circuit: unpowered checks for shorts and
polarity, a current-limited supply with agreed limits, rail and consumption
measurements, then reset, debug and interface tests, with expected and observed
values recorded against the board revision. Don't energise anything yourself.
Simulation covers only the models and conditions evaluated; ERC and DRC check the
design as drawn against the configured rules. Neither proves function, safety,
footprint correctness, manufacturability or compliance. Mains, batteries, high
power, RF, high-speed and regulated work need a competent human engineer and a
physical test plan.
