# mycar_sim: DonkeyCar driving the splat track in the Unity sim

A DonkeyCar 5.4 car folder that drives the Unity splat sim (`../unity/`) instead of the real car. It records
160x120 tubs in the same format as the real car's, so real and sim tubs can be trained together.

| File | What |
|---|---|
| `myconfig.py` (end of file) | sim settings: `DONKEY_GYM = True`, `DONKEY_SIM_PATH`, `SIM_TRACK` (`"dataset1"` or `"track2"`), camera matched to the capture camera (height, 2.4° down, 80° vertical FOV) |
| `donkey_track2.py` | registers the gym ids `donkey-track2-v0` and `donkey-dataset1-v0` (gym-donkeycar has one id per scene) |
| `manage.py`, `config.py`, `train.py`, `calibrate.py` | stock DonkeyCar templates |

## Quick start (Windows, prebuilt sim)

1. Download `robocar_splat_sim_windows.zip` from the [sim-assets-2026-12-09 release](https://github.com/UCSD-Silberman-Classes-and-Projects/UCSD-ECEMAE148-FALL_26-Final_Project-Team-9/releases/tag/sim-assets-2026-12-09)
   and unzip it, for example to `C:\Users\<you>\Downloads\`. You get `DonkeycarSim\donkey_sim.exe`.
2. Install DonkeyCar 5.4 with the sim extras in a conda env (`pip install donkeycar[pc]` and `gym-donkeycar`).
3. In `myconfig.py`, set `DONKEY_SIM_PATH` to that `donkey_sim.exe` and `SIM_TRACK` to `"dataset1"` or `"track2"`.
4. `conda activate donkey`, `cd mycar_sim`, `python manage.py drive`. The sim window opens by itself and loads the
   track (about 20 s). Open http://localhost:8887 and drive with the on-screen joystick or the keyboard (I/J/K/L).
5. To let a trained model drive: `python manage.py drive --model models/<name>.h5`, then pick **Local Pilot** in the
   web page's mode menu.

To drive the Unity game by hand without DonkeyCar, just run `donkey_sim.exe`, click a track, and use the arrow keys
or W/A/S/D.

## Use

1. Build the sim (`../unity/README.md`, Part 1), or use an existing build. Set `DONKEY_SIM_PATH` in `myconfig.py`
   to its `.exe`, or to `"remote"` if you start the sim yourself.
2. `python manage.py drive`, then open http://localhost:8887 and drive. It records while throttle > 0.
   Tubs go to `data/`.
3. `python ../unity/splat_track_kit/tools/split_tub.py data --out tubs` splits them per session and track.
4. Train on real and sim tubs together:
   `donkey train --tub data/tub_real,tubs/<sim tub> --model models/mix.h5`.

`data/`, `tubs/`, `models/` and `logs/` are not tracked.
