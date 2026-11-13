---
name: hardware-integration
description: Coordinate native KiCad board and FreeCAD enclosure revisions, interface ownership, STEP exchange, fit evidence and revision-matched release candidates. Use when mounts, outline, connectors, component envelopes or enclosure changes cross the ECAD/MCAD boundary.
---
# Board and enclosure integration

Treat a pair of native revisions as one product interface. KiCad owns the
released board outline, mounting holes and connector placement; FreeCAD owns the
enclosure and the mechanical manufacturing definition, unless the user has agreed
otherwise. Neither side quietly overwrites the other's master; conflicts go to
the user.

## One revisioned interface

Before exchanging geometry, write a short interface agreement:

- Native ECAD and MCAD file revisions and hashes, and library and model versions.
- Units; origin; X/Y/Z axes and handedness; board top and bottom and which side is
  viewed; rotation and Z placement; board thickness and tolerance assumptions.
- Board outline and holes (coordinates, diameters, fastening method), connector
  placement and orientation, mating and cable envelopes with bend space,
  component heights, keepouts, and any missing models or dimensions.
- The clearance and assembly checks required, manufacturing assumptions, export
  settings, and who accepts a change to the interface.

Claiming a real component's envelope needs that exact part's facts. A generic box
can stand in as an explicitly synthetic fixture; it can't prove fit for an
unknown package. A missing connector model is an unresolved input, not empty
space that a collision check has proven safe.

## STEP exchange and fit evidence

Start with a revisioned KiCad board STEP export, imported into a FreeCAD copy you
own. This path was checked once with KiCad 10.0.8 and FreeCAD 1.1.4 on a
synthetic connector and open tray, including rejecting the old opening after the
connector moved. Capture version, help and settings for the pair you actually use.

1. Freeze the board, libraries and model inventory. Choose the STEP origin,
   component filters and the DNP and model-substitution options explicitly, and
   record missing models instead of silently dropping them. Tie the export's hash
   and settings to its board.
2. Import into your mechanical copy. Check units, orientation, viewed side, Z and
   thickness using an asymmetric connector or marker, so that mirroring can't
   hide behind a symmetric hole pattern. Measure native reference points.
3. Measure holes, bosses, clearances, connector and cable insertion, fastener and
   tool access and assembly order against the agreement. Look at the relevant
   views and sections and at the tolerance extremes; collision-free numbers alone
   don't establish that it assembles, holds or fits when made.
4. Give a reviewer the exact native pair, the interface agreement, the export,
   the measurements and views, and the methods and hashes behind them.

STEP transfers placed geometry, not nets, constraints or parametric history. In
testing, KiCad's default stackup exported a board whose thickness and Z did not
match the requirement, so check both. StepUp's push/pull is optional and only
after proof on copies: its support list stops at FreeCAD 1.0.

## Invalidate what changed

Moving a connector makes a new ECAD revision and invalidates the affected
routing, return paths, connector envelopes and the enclosure assessment.
Regenerate the STEP and redo the MCAD evidence before reviewing the new pair.
Changing a boss, wall, material or fastening can invalidate thermal, insulation
or antenna assumptions. Never combine an old export or assessment with a new
master and call the assembly checked.

Deliver a revision-matched manufacturing candidate: mechanical drawings, BOM and
exports, and the electrical BOM, CPL, Gerber, drill and assembly files, each
naming its native revision and variant. Inspect the outputs themselves; a list of
generated filenames proves nothing.

Fabrication, upload, purchasing, flashing and applying power each need the user's
explicit go-ahead. Human engineering review, physical fit and function,
instrumented bring-up and compliance stay open until someone does them on known
hardware revisions.
