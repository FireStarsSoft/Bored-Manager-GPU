# Changelog

All notable changes to the GPU module. Versions are independent of the app's.
From 2.3.5 the module needs Bored Manager **0.4.0**, for the `initialFrom`
field source on the Auto power cap page.

## 2.3.8

- **Declares the storage it uses.** Bored Manager 0.5.0 lets a module say in its
  manifest what it needs kept for it, and grants that rather than applying one
  fixed cap to everything. This module asks for what it already used: the same
  512 KB for its settings and for what it remembers per machine.
  It writes one history stream of its own (`gpu`) and is granted 32 MB of the
  metrics store for it.
- **Nothing else changed**, and nothing about it needs a newer app. `minAppVersion`
  is untouched: an app that has never heard of a `storage` block ignores it, so
  this release installs on 0.4.3 exactly as the previous one did. On 0.5.0 and
  later it also shows up in Settings → Data & storage with its own figures.

## 2.3.7

- **The module now lives in its own repository** and is installed rather than
  shipped: [FireStarsSoft/Bored-Manager-GPU](https://github.com/FireStarsSoft/Bored-Manager-GPU).
  Bored Manager 0.4.2 is the first release that does not bundle it - get it from
  Settings → Modules (the official list, `FireStarsSoft/Bored-Manager-GPU`, or the
  release zip). An install that already has 2.3.6 keeps working untouched
  across the app update, and updating to 2.3.7 keeps its auto power cap settings and history:
  nothing about the module's behaviour, manifest ids or stored shapes changed
  here.
- README: an Installing section, since the module is no longer in the app
  download, and a link back to the repository.
- `minAppVersion` corrected to **0.4.0**. The manifest said `0.0.1`, which
  had been true until 2.3.5 put the `initialFrom` field source on the Auto
  power cap page - a field kind the app only understands from 0.4.0. An
  older app would have accepted the archive and then refused the page's own
  spec, which reads as a broken module rather than as a version floor.

## 2.3.6

- Removed the dead `autoCapStatus` method. The Auto power cap page reads the
  `autocap` stream, and a surface opened between emits is seeded from
  `snapshots()` - the method had no caller.
- README rewritten to describe how metrics are actually collected since 2.3.0:
  one persistent `nvidia-smi -lms` stream per machine, with a per-tick poller
  only as the fallback after repeated stream failures.

## 2.3.5

- **Fixed: the "Auto power cap" schedule form always opened on the built-in
  defaults, so pressing "Save schedule" to change one of the two values quietly
  reset the other** - a 60-second check interval went back to 10 seconds. Both
  fields now start from the watcher's saved settings (using the new
  `initialFrom` field source, which needs Bored Manager 0.4.0).

## 2.3.4

- **Fixed: every line the auto power-cap watcher logs was timestamped in the
  server's own locale/timezone, not the viewer's.** It reads in the viewer's
  own locale now.

## 2.3.3

- **Fixed: every chart (Utilisation, VRAM, Temperature, Power, and the
  Overview cards) always showed the last five minutes regardless of the
  page's chart window, and could never show more even with metrics history
  enabled.** They now honour the window and can go back as far as history is
  kept.

## 2.3.2

- **Fixed: the GPU pages and cards said "No GPU detected" until the next tick.**
  What a freshly loaded page is seeded with was the whole history ring, but the
  `snapshot` stream is declared as a single latest reading - so every path the
  pages read resolved to nothing and they rendered their "no GPU" branch. With
  the GPU interval paused, or its detail collector gated on a tab that was not
  open, they stayed that way.

## 2.3.1

- Persistence, clock lock and clock reset refuse an index that has no GPU reading, the same way a power-limit change already did — they no longer call `nvidia-smi` with a made-up card number.

## 2.3.0

- Keeps the main GPU metrics query alive with `nvidia-smi -lms` instead of starting it on every tick. Compute-process data remains current through one bounded query per streamed sample.
- A stream that fails uses 1s/2s retry backoff, then falls back to the previous per-tick query for the rest of that connection after three consecutive failures. Changing interval, hiding a tab-gated collector, disconnecting, or disabling the module always kills the stream.
- Auto power cap now treats a failed Docker/NVIDIA busy probe as unknown and leaves caps untouched. Stopping or reconfiguring the watcher invalidates an in-flight probe before it can apply stale results.

## 2.2.2

- Adds an opt-in “while page/card is visible” mode for the metrics poller. The default remains Always, preserving continuous history; the automatic power-cap watcher is never visibility-gated.

## 2.2.1

- Caches the stable GPU UUID-to-index map, removing one `nvidia-smi` process from normal metric ticks. A previously unseen process UUID automatically schedules a map refresh on the next tick.

## 2.2.0

- Display name is **GPU** (was NVIDIA GPU). Sidebar, Settings and Overview group labels follow `manifest.name`.
- Overview **GPU** card is now **GPU utilisation**: a dual-axis chart of utilisation (%) and temperature (°C). The short process list moved off this card — use **GPU processes**.
- New Overview widget **GPU power** (on by default): draw and the current cap, the same series as the Dashboard Power chart. Each GPU card can be switched off in Settings → Overview.

## 2.1.1

- Killing a compute process refuses a non-integer or pid ≤ 1 before `kill` is run.

## 2.1.0

- The auto power cap works per GPU instead of on one index typed into a box. The **Auto power cap** page lists every GPU the machine reports; opening a row offers its two caps, prefilled with the minimum and maximum that GPU allows.
- Watts are checked against the range the driver reports before anything is run. An empty number field used to arrive as `0` and be sent to `nvidia-smi` as `-pl 0`; it is now refused with the allowed range in the message. The same check guards setting a limit by hand.
- What to watch is saved per machine, so it survives a reconnect, an app restart and a reboot. It used to live only in memory, which meant a watcher that had already changed a cap forgot it was supposed to change it back.
- Busy can now mean "a compute process is on that GPU" (`nvidia-smi`) instead of only "a container is running somewhere on the machine" (`docker ps`).
- The GPU table gained the minimum, maximum and default power limits (`power.min_limit`, `power.max_limit`, `power.default_limit`) and the current draw; the watcher's log is shown on the page instead of being collected and thrown away.
- Methods: `autoCapStart` no longer takes arguments (it resumes what is saved). New `autoCapSet`, `autoCapClear`, `autoCapConfigure` and `autoCapLogTail`.
- Pages with no GPU say what to check instead of showing a card with nothing in it.

## 2.0.0

- Moved to API v2: the UI is declared in `ui/pages/*.json` (Dashboard + Auto power cap) and `ui/widgets/*.json`. The app renders the pages; this module no longer ships React. Install, update and reload no longer rebuild or restart the app.

## 1.0.0

- First version as a Bored Manager module. The page, the charts, the controls and the auto power cap behave as before.
- Killing a compute process now runs `kill -KILL` from this module instead of going through the Processes feature, so the GPU page keeps working when the Processes module is disabled or uninstalled.
- The two Overview widgets are enabled through Settings → Overview, and the whole module can be disabled or uninstalled in Settings → Modules.
