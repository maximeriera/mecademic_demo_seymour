# Seymour demo cell

A SCARA picks parts from an Asyril Eye+ feeder and presents each one at a station. There a Meca500 carrying an LMI line sensor measures it. A second Meca500 inserts the part, corrected by the measured offsets, and a second scan checks the insertion. One PROD cycle handles one part.

This folder is a workspace of the Mecademic demo app (`../mecademic_demo_app`). The app provides the web UI, the device drivers and the task runner. This folder provides the cell's devices (`config.yaml`), its sequences (`*.py`), its tunable values (`context.yaml`) and an operator page (`custom_view/`).

## Run it

On the demo box: `docker compose up -d` in `~/demo_ws` starts the app on this workspace (http://localhost:8080, or through nginx on port 80). After editing a file here, use **Settings > Workspace > RELOAD CODE**. You don't need to restart the container.

Without Docker:

```bash
python ../mecademic_demo_app/app.py --workspace .
```

Press **INITIALIZE**, which connects, activates and homes every robot and puts the Asyril in production. Then press **HOME**, then **START** on the Production tab. **STOP** ends after the current cycle and homes. **ABORT** stops at once.

The **Custom view** link in the sidebar (`/view/`) opens the process page, made for watching the cell rather than driving it (use the controller for that). It has a compact process flow (Asyril → SCARA pick → fixed position → LMI scan → Meca500 insert) that lights the station of the running step, the live Asyril and LMI views embedded from the devices' own web UIs, production counters, a trend of the scan X/Z, the last scans and the manual actions. See [Process page](#process-page-custom-view).

## Devices

| Name in code | Type | Address | Role |
|---|---|---|---|
| `scara` | Mecademic (`mecademic`) | 192.168.0.30 | Picks from the Asyril with vacuum and presents the part |
| `meca_lmi` | Mecademic (`mecademic`) | 192.168.0.20 | Carries the LMI sensor through the scan |
| `meca_insert` | Mecademic (`mecademic`) | 192.168.0.21 | Inserts the part, corrected by the scan |
| `lmi_sensor` | LMI Gocator (`lmi`) | 192.168.0.10, ports 8190 | Measures x / z of the part |
| `asyril` | Asyril Eye+ (`asyril`) | 192.168.0.60, recipe 13843 | Presents parts and returns their pose. Calibration recipe: 13186 |

## Robot programs

All motion lives in programs saved on the controllers. They must exist there before PROD runs. `robot_programs.py` lists them. The descriptions below come from how the code uses each program, so confirm them on the controllers.

| Robot | Program | What it does | Robot variables it reads | Called from |
|---|---|---|---|---|
| `scara` | `11` | Home / safe pose | – | HOME, Retract, *Release SCARA part* |
| `scara` | `12` | Pick from the feeder | `PickPose.x`, `PickPose.y`, `PickPose.rz` | Pick, *Asyril pick* |
| `scara` | `13` | Present the part at the station | – | Present part |
| `scara` | `14` | Release the held part | – | HOME (part held), Retract, *Release SCARA part* |
| `scara` | `stand_pick` / `calib_place` / `calib_pick` / `stand_place` | Calibration target handling | `CalibPoses.x`, `CalibPoses.y` | CALIBRATION |
| `meca_lmi` | `21` | Home pose | – | HOME |
| `meca_lmi` | `22` | Parked, ready to scan | – | HOME, Pick part and pre-scan (first cycle only) |
| `meca_lmi` | `23` | Approach the scan start | – | Present part |
| `meca_lmi` | `24` | Scan pass. Sets checkpoint **222** where the sensor must trigger | – | Pre-scan, Scan part, Verify insertion, *Scan* |
| `meca_insert` | `31` | Standby | – | HOME |
| `meca_insert` | `32` | Ready above the station | – | Pre-scan, Present part |
| `meca_insert` | `insertion` | Insert | `x_offset`, `z_offset` (mm) | Insert part |
| `meca_insert` | `retract_from_inspect` | Retract from the station | – | Pre-scan, Retract |

**How Python waits for a program.** The new framework's standard waits for a `SetCheckpoint(<n>)` on the program's last line. A `WaitIdle()` right after `StartProgram` can in principle return too early in the app's asynchronous mode. These programs don't end with a checkpoint yet, so they are still waited for with `WaitIdle()`, as before. To switch a program over, add `SetCheckpoint(<n>)` as its last line on the controller and put `<n>` in its `Program(...)` entry in `robot_programs.py`. No other file changes. Use numbers 1-9 for home/calibration programs and 11+ for production, unique per robot.

## Sequences

| Task | Steps |
|---|---|
| PROD cycle | Pick part and pre-scan → Present part → Scan part → Insert part → Verify insertion → Retract |
| HOME | Park LMI robot → Home SCARA (releases a held part) → Home insertion robot → Home LMI robot |
| CALIBRATION | Start feeder calibration → Take calibration target → Capture calibration images (4 poses) → Return calibration target → Compute calibration → Restart feeder production |
| SHIPMENT | Not defined for this cell yet (logs and does nothing) |

In a cycle:
- **Pick part and pre-scan** runs two branches at the same time:
  - **Pick:** the Asyril takes a fresh image and gives a pose, then the SCARA picks (`12`), until the vacuum holds a part. The feeder is shaken after each miss. If the SCARA already holds a part, it is used. If no part is held after `max_pick_attempts`, the cycle ends there without a fault and the next cycle tries again.
  - **Pre-scan:** `meca_lmi` is parked (`22`), on the first cycle only. `meca_insert` goes to `32` and turns J6 by +180° at 50 % joint velocity (Python-side moves). `meca_lmi` runs a scan pass (`24`), whose result is not read. `meca_insert` turns J6 back and starts `retract_from_inspect`.
- **Present part** waits for `meca_lmi` and `meca_insert` to be idle, then runs `32` and `13` together, then `23`.
- **Insert part** and **Verify insertion** only run when one of the `scan_retries` scans gave a valid x and z. Otherwise the part is not inserted (`scan_fail_count` + 1) and the cycle goes on to Retract.
- The insertion offsets are `x_offset = −x + insert_y_offset_mm` and `z_offset = −z + insert_z_offset_mm`.
- In **Retract**, `meca_insert` runs `retract_from_inspect` and the SCARA runs `11` then `14`. The cycle then waits for all three robots. `meca_insert` and `meca_lmi` stay where they are: the next cycle starts from there.

## Manual actions (Manual tab and custom view)

| Button | What it does |
|---|---|
| Scan (inspection only) | One scan pass with `meca_lmi` + LMI. The result goes to the log and the custom view |
| Asyril pick | The Asyril takes a fresh image and the SCARA picks one part and keeps it. Faults if the feeder has none |
| Release SCARA part | The SCARA releases its part, then goes home |
| Shake feeder | Vibrates the Asyril and prepares a new part. No robot moves |

They call the same functions as the PROD cycle (`prod.py`) and don't change the PROD counters.

## Process page (custom view)

`custom_view/index.html` uses no CDN and polls the app once a second (`/api/status`, `/api/info`, `/api/prod/metrics`, `/api/context`, `/api/data/read`). `prod.py` publishes three channels for it:

| Channel | Published by | Value |
|---|---|---|
| `pick` | `asyril_pick()` | `{ok, x, y, rz}`: the pose the Asyril returned |
| `scan` | `scan_once()` | `{ok, x_mm, z_mm}` |
| `insert` | `prod_cycle()`, Insert part | `{x_offset_mm, z_offset_mm}`: the correction sent to `meca_insert` |

The two live views are iframes pointed straight at the devices, so the browser must reach 192.168.0.x. Their hosts come from the `ip_address` values in `config.yaml`. The `EMBEDS` block at the top of the page's script holds everything else:

- **Asyril**: `http://<asyril>/dashboard/image`, the EYE+ Studio dashboard in image mode (the platform image with the detected parts). Use `/dashboard` for the full dashboard. If EYE+ asks for a login inside the frame, log in once and the browser keeps the session.
- **LMI**: GoPxL's own embed mode, `http://<sensor>/?visualizerOnly=true&displayedOutputs=…&viewMode=surface&…`. It shows the 3D surface with the ProfileCircle tool graphics and no GoPxL menus. To change what it shows:
  1. In GoPxL, set up the view you want.
  2. Click the chain icon next to "Pin an output" ("Copy displayed outputs for use in GoHMI").
  3. Paste the URL into `EMBEDS.gopxl.url`.

  The available output ids are listed at `http://<sensor>/api/dataSources`.
- Every 10 s the page checks that each device answers. If one is off, its panel says so and has a Retry button; it comes back by itself. **Reload** reloads a frame and **Open … ↗** opens the full vendor UI in a new tab.
- If visitors ever need the page from outside the 192.168.0.x network, add nginx reverse proxies on extra ports (one per device, websockets included: EYE+ uses `/stream`, GoPxL uses `ws/…`). Then point `EMBEDS` at them. A sub-path does not work because both UIs load their files from `/`.

## Params and variables (Variables tab)

| Name | Kind | Default | Meaning |
|---|---|---|---|
| `program_timeout_s` | param | 120 | Longest one robot program may take before the task faults (s) |
| `scara_vacuum_threshold_kpa` | param | 60 | Vacuum (absolute, kPa) above which the SCARA holds a part |
| `max_pick_attempts` | param | 5 | Pick attempts per cycle. No part after all of them ends the cycle (no fault) |
| `scan_retries` | param | 2 | Scans per cycle until x and z are valid |
| `insert_y_offset_mm` | param | 0.2 | Added to `x_offset` of `meca_insert` (mm) |
| `insert_z_offset_mm` | param | 0 | Added to `z_offset` of `meca_insert` (mm) |
| `scan_settle_s` | param | 0.5 | Pause after a scan pass before reading the result (s) |
| `cycle_wait_s` | param | 0 | Idle pause between cycles (s) |
| `part_count` | variable | 0 | Parts inserted |
| `pick_try_count`, `pick_success_count` | variable | 0 | Pick attempts / successful picks |
| `scan_try_count`, `scan_success_count` | variable | 0 | Scans / valid scans |
| `scan_fail_count` | variable | 0 | Cycles without a valid scan |
| `last_scan_x_mm`, `last_scan_z_mm` | variable | 0 | Last valid measurement (mm) |
| `lmi_robot_in_position` | variable | false | `meca_lmi` already parked for the next scan (reset at PROD start) |

The counters (`part_count` to `scan_fail_count`) reset at each PROD start and are kept across app restarts (`context.state.json`).

## Files

| File | Contents |
|---|---|
| `config.yaml` | Devices, manual actions, declared step sequences |
| `context.yaml` | Params and variables |
| `prod.py` | `prod_cycle()`, plus the building blocks shared with the manual actions |
| `home.py`, `calib.py`, `shipment.py` | HOME, CALIBRATION and SHIPMENT tasks |
| `manual_actions.py` | Manual tab buttons |
| `robot_programs.py` | Every robot program the workspace starts, and how each is waited for |
| `cell_tools.py` | Framework helpers: checkpoints, parallel branches, simulation stand-ins (copied unchanged from the new-workspace skill) |
| `custom_view/` | The process page at `/view/` (embedded Asyril and LMI views, see above) |
| `backups/` | Robot backups made from Settings > Backup / Restore |

## Before the next run on hardware

- [ ] Confirm the program descriptions in the table above. They come from how the code uses each program.
- [ ] Check that `program_timeout_s` (120 s) covers the longest program, the calibration ones included. Before the migration there was no timeout.
- [ ] When convenient, end each program with `SetCheckpoint(<n>)` and fill in `robot_programs.py` (see "How Python waits for a program").

## Tested

- 2026-11-25, simulated: `check_workspace.py` (new-workspace skill) reported 0 errors and 0 warnings. INITIALIZE, HOME, CALIBRATION, SHIPMENT, the 4 manual actions and 4 PROD cycles + STOP ran on simulated devices. The custom view was loaded against the running app.
- 2026-11-25, branch tests with scripted fake devices: pick after a feeder shake, part already held, max pick attempts, near-vertical parts, invalid scans, `meca_lmi` parked on the first cycle only. The robot program order per robot matches the pre-migration code.
- 2026-11-25, ported `origin/old` (`ce4d9e4`, the last version that ran on the cell): pick in parallel with the pre-scan, fresh Asyril image per pick, 5 pick attempts without a fault, 2 scans, insertion offset params, shorter retract. Simulated run and checker: 0 errors, 0 warnings. Branch tests with scripted fakes check the program order per robot against `origin/old`.
- Hardware: the ported version has not run on the cell yet.
