# Initial native execution: Linux FreeCAD Flatpak

Use this reference before a macro run. The path below was proven on Fedora Linux 44
x86_64 with FreeCAD Flatpak 1.1.4 (build 45039) and its bundled `freecadcmd` with
`GuiUp=0`. That proof covered constrained sketches, Pad/Pocket, a parameter edit,
save and reopen in a fresh process, and a KiCad STEP import. GUI use is untested.

## Recompute calls and measured changes

Record the return from `doc.recompute()` and relevant touched/object states, not just
that the call ran. In the plate check, build stages returned 2 and 6 and fresh
reopens returned 0, then measured the loaded shapes. No forced full regeneration or
isolated pre-call measurement was performed; load-time processing was undetermined.
Neither cache use nor non-use follows. Correct saved features and geometry after
reopen establish persistence, not a forced rebuild of an already-up-to-date document.
For an intended edit, show the parameter change and resulting geometry separately.

## Why `.FCMacro` and explicit results

FreeCAD 1.1.4's [.py file processor](https://github.com/FreeCAD/FreeCAD/blob/1.1.4/src/App/Application.cpp#L2835-L2877)
first imports the file; an uncaught exception can trigger a second execution as
`__main__`, replaying mutations. That fallback was source-inspected, not exercised.
The `.FCMacro` branch invokes one `runFile`. In the native probe an uncaught-error
macro appended one marker and exited zero: the log contained the exception, but the
exit code did not fail. This is one bounded observation, not exactly-once assurance.

Use a reviewed, self-authored macro in one owned headless process. Give each attempt
a new run ID and output path; reject pre-existing outputs rather than deleting old
evidence. Require a matching explicit success record after all native checks and
save/reopen verification. Missing, predecessor-run and explicit-failure records
must fail acceptance. Record native diagnostics even if the process exits zero.

## Scope each process, not the user's installation

Resolve a new owned absolute working directory, its macro and all output/config/temp
paths from the current task. Inspect effects and native command availability
first; no application is launched merely by reading this reference. The following
command form retains the tested restrictions, substituting owned paths. It is not
a portable runner or evidence that another installation supports the same command.

Before use, create `home`, `config`, `data`, `cache` and `tmp` directories under a
`$root` you own, and put the reviewed macro at `$macro` inside it.
Run in foreground from `$root`, with the task's approved time bound (the proof used
90 seconds plus a 5-second termination bound):

```sh
timeout --signal=TERM --kill-after=5s 90s flatpak run \
  --sandbox --die-with-parent --nofilesystem=host:reset \
  --filesystem="$root" --no-session-bus --no-a11y-bus --no-documents-portal \
  --unshare=network --unshare=ipc --nosocket=x11 --nosocket=wayland \
  --nodevice=all --command=freecadcmd --cwd="$root" \
  --env=HOME="$root/home" --env=XDG_CONFIG_HOME="$root/config" \
  --env=XDG_DATA_HOME="$root/data" --env=XDG_CACHE_HOME="$root/cache" \
  --env=FREECAD_USER_HOME="$root/config" --env=FREECAD_USER_DATA="$root/data" \
  --env=FREECAD_USER_TEMP="$root/tmp" --env=TMPDIR="$root/tmp" \
  --env=QT_QPA_PLATFORM=offscreen org.freecad.FreeCAD \
  --user-cfg "$root/config/user.cfg" --system-cfg "$root/config/system.cfg" "$macro"
```

Check resolved native config paths and versions; per-process redirects avoid writing
the user's settings. Do not set persistent Flatpak overrides, grant the whole home,
attach a user's GUI or switch to the MCP bridge to make a failing command work.
Native Python is arbitrary code. Reviewed effects and these launch restrictions
are not a general secure execution service. Keep credentials/unrelated documents
outside the environment. On timeout inspect owned leftovers/artifacts before deciding
what to stop or repair; no blind retry and no killing unrelated processes.

The `freecad` MCP server is enabled and drives the user's running FreeCAD GUI, so
it is for interactive work the user asked for, not a substitute for the headless
path above. [#184](https://github.com/neka-nat/freecad-mcp/pull/184), released in
freecad-mcp v0.1.32, stops the client replaying a call after a lost response
([#183](https://github.com/neka-nat/freecad-mcp/issues/183)); it still disclaims
exactly-once. A lost response raises an error saying the change may already have
applied: inspect the document before retrying a modifying call. Other native
installations are unverified alternatives, not a promised platform matrix.
