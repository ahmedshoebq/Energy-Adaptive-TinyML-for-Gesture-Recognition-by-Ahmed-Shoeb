# Energy Adaptive TinyML or Gesture-Recognition by Ahmed-Shoeb
Energy-adaptive TinyML gesture recognition on Arduino Nano 33 BLE Sense Rev2. It switches between 3 on-device models by energy level and confidence, with a live web dashboard.
<h1 align="center">⚡ Energy-Adaptive TinyML for Gesture Recognition</h1>

<p align="center"><b>Three neural networks on one microcontroller. The board picks which one to run from the energy left and how sure it is.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino-Nano%2033%20BLE%20Sense%20Rev2-00979D?logo=arduino&logoColor=white" alt="Arduino"/>
  <img src="https://img.shields.io/badge/TensorFlow%20Lite-Micro-FF6F00?logo=tensorflow&logoColor=white" alt="TFLite Micro"/>
  <img src="https://img.shields.io/badge/Training-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white" alt="Colab"/>
  <img src="https://img.shields.io/badge/Dashboard-Web%20Bluetooth%20%2B%20USB-0082FC?logo=bluetooth&logoColor=white" alt="Bluetooth"/>
  <img src="https://img.shields.io/badge/UniTN-Low--Power%20Embedded%20Systems%202025%2F26-003366" alt="Course"/>
</p>

<p align="center">
  <a href="#-main-finding">Main finding</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-results">Results</a> •
  <a href="#-how-to-run">How to run</a> •
  <a href="#-repository-layout">Repository layout</a> •
  <a href="#-limitations">Limitations</a>
</p>

<p align="center">🎥 <b>Demo video:</b> <i>add link here</i></p>

---

## 🎯 Main finding

> [!IMPORTANT]
> **The biggest model is not always the best choice.**
>
> - Large uses about **4× more** estimated inference energy than Small.
> - Large was the **most sensitive** to hand and session changes (but the best under large tilts).
> - A **confidence cascade** (Small first, Large only when unsure) keeps about the same accuracy with **58–79% less** estimated inference energy.

---

## 🧠 How it works

Four gestures: **idle · punch · throw · wave**

```mermaid
flowchart LR
    A["IMU<br/>50 Hz"] --> B["1 s window<br/>50 samples x 6 axes"]
    B --> C["60 features"]
    C --> D{"Policy"}
    D -->|"energy high"| L["Large"]
    D -->|"energy medium"| M["Medium"]
    D -->|"energy low"| S["Small"]
    L --> G["Gesture +<br/>confidence"]
    M --> G
    S --> G
    G --> W["Web dashboard<br/>USB / Bluetooth"]
```

| Part | Details |
|---|---|
| **Features** | mean, std, rms, min, max + FFT power (bins 1–5), for each of the 6 axes |
| **Models** | **Large** 128-64-32 (18,276 params) · **Medium** 64-32 (6,116) · **Small** 32 (2,084) |
| **Format** | TFLite Micro, float32 (int8 versions also exported and timed) |
| **Accepted output** | confidence ≥ 0.70 **and** the same class 2 windows in a row; otherwise "uncertain" |

### 🔀 How the model is chosen

| Policy | Rule |
|---|---|
| 🔋 **Battery rule** | Goes down Large → Medium at 70% and Medium → Small at 30%. Goes back up at 35% and 75% (hysteresis, so it does not jump back and forth). |
| 🎚️ **Cascade** | Run Small first. If confidence < 0.85, also run Large. |
| 📌 **Fixed** | Always Large or always Small (for comparison). |

### 🔌 How energy is counted

> [!NOTE]
> **Energy is estimated, not measured:** $E = P \cdot t$
> - $P = 9.98$ mW, from the nRF52840 datasheet (64 MHz, 3.0 V)
> - $t$ = time measured on the board with `micros()` (features + model)
>
> **The energy buffer is simulated in software:** 4000 µJ in the firmware (5000 µJ in the offline simulator), with optional harvesting of 25 µJ per window.

---

## 📊 Results

### 1️⃣ Speed and energy on the board

200 runs per model, variation < 0.2%. Feature extraction takes 0.46 ms.

| Model | float32 time | int8 time | Est. energy per window<br/>(float32, incl. features) |
|---|:---:|:---:|:---:|
| Large | 3.44 ms | 1.83 ms | 38.9 µJ |
| Medium | 1.26 ms | 0.72 ms | 17.2 µJ |
| Small | 0.51 ms | 0.30 ms | **9.7 µJ** |

int8 is **1.7–1.9× faster** and **2.8× smaller**, with no accuracy loss.

### 2️⃣ Accuracy when conditions change (offline test sets)

| Test | Large | Medium | Small |
|---|:---:|:---:|:---:|
| Right hand (same as training) | 0.98 | 0.98 | 0.98 |
| Left hand | **0.60** | 0.875 | **0.925** |
| Tilt ≤ 30° | 0.95 | 0.95 | 0.95 |

- Left hand, Large vs Small: McNemar p = 0.0002.
- All tilt angles: Large is better than Small (p < 1e-5).
- All significant results still hold after a Holm correction over the 12 tests.

<p align="center">
  <img src="results/fig_cascade.png" alt="Accuracy vs estimated energy per window for each test set" width="100%"/>
  <br/>
  <em>Accuracy vs estimated energy per window on each test set. Purple line: cascade at different thresholds τ.</em>
</p>

### 3️⃣ Live on the board

| What | Result |
|---|---|
| ✋ Left hand, live (2 runs) | Small **71–74%** vs Large **45–50%** accepted & correct<br/>(combined CMH p = 0.002; runs not paired) |
| 🎚️ Cascade: how often Large is needed | **2.6%** of windows |
| ⚡ Cascade energy (estimated) | **16.2 µJ** per window<br/>**−79%** vs always-Large live (77 µJ), **−58%** vs Large on the bench (38.9 µJ) |
| 📶 Bluetooth effect on Large | 3.95 ms with BLE off vs 8–9 ms with BLE on (controlled test) |
| 🔁 Battery rule with harvesting | 64 Small ↔ Medium switches in 25 min ("flapping"):<br/>Medium uses ≈ 38 µJ live, more than the 25 µJ harvested |

---

## 🚀 How to run

> [!WARNING]
> Power the board **only through its own USB port**. Nothing needs to be wired to the pins.

### Record data (optional)

1. Open `first_data_accumulation_code/first_data_accumulation_code.ino`.
2. Set `LABEL` (idle, punch, throw, wave) and `NUM_WINDOWS` (40 = training, 10 = test), then upload.
3. Do the gesture, then copy the Serial Monitor output into a `.csv` file.

### Board

1. Arduino IDE → **Boards Manager** → install **Arduino Mbed OS Nano Boards**.
2. Install the libraries: **ArduinoBLE**, **Arduino_BMI270_BMM150**, and a TensorFlow Lite Micro library that provides `TensorFlowLite.h`.
3. Open `LPES_demo/lpes_ble_demo/lpes_ble_demo.ino`, select **Arduino Nano 33 BLE**, and upload.
4. If the upload hangs, double-press **RST** and select the new COM port.

### Dashboard

1. Close the Arduino Serial Monitor (it blocks the USB port).
2. Open `LPES_demo/dashboard.html` in **Chrome** (desktop).
3. Click **Connect USB** or **Connect Bluetooth → LPES-ML**. Do not pair the board in the Windows Bluetooth settings; connect only from Chrome.
4. Use the controls: policy (Battery rule / Cascade / Fixed), buffer level, harvesting, fast drain, pause.
5. Click **Export log (CSV)** and **Analyse session** for a full report.

### Notebook

1. Open `energy_adaptive_tinyml_training.ipynb` in Google Colab.
2. Run all cells and upload the CSVs from `for collab/` (and `left test files for collab/` for the left-hand test).
3. Add the blocks from `LPES_final/colab_cells.py` at the end, one cell each, and run them in order.

---

## 📁 Repository layout

**📄 Documents**

| Folder / file | What it is |
|---|---|
| `README.md` | This page |
| `docs/proposal.md` | Original project proposal |

**1️⃣ Recording data**

| Folder / file | What it is |
|---|---|
| `first_data_accumulation_code/` | Sketch that records training data (right hand) |
| `first_data_accumulation_code_left/` | Same sketch, used for the left hand |
| `test_data_code/` | Sketch that records test data (10 windows) |
| `idle/` `punch/` `throw/` `wave/` | Raw recordings, one folder per gesture (`.txt` + `.csv`) |
| `punch 2/` | Second punch recording + its sketches |
| `for collab/` | The 10 right-hand CSVs used in Colab |
| `left test files for collab/` | Left-hand test CSVs |

**2️⃣ Training (Google Colab)**

| Folder / file | What it is |
|---|---|
| `energy_adaptive_tinyml_training.ipynb` | Training notebook |
| `features_train.csv`, `features_test.csv` | The 60 features per window |
| `model_large.h`, `model_medium.h`, `model_small_int8.h` | Exported models |
| `results/` | Analysis results: Pareto, cascade, McNemar, simulator |

**3️⃣ Board sketches** (in the order they were made)

| Folder | What it is |
|---|---|
| `step_a_small/` | First test: Small model only |
| `step_b_adaptive/` | 3 models + battery switching |
| `step_b_adaptive_left/` | Same sketch, with the models used for the left-hand test |
| `v2/` | Model files used by `step_b_adaptive` |
| `timing_all/` | Timing test (float32 + int8, 200 runs per model) |
| `LPES_demo/` | **Final firmware + web dashboard** |
| `LPES_final/` | Analysis cells (`colab_cells.py`) + steps |

**4️⃣ Experiments** (not adopted)

| Folder / file | What it is |
|---|---|
| `cell_aug.py`, `results_aug/` | Augmentation (mirror + rotation) |
| `cell_lefttrain.py`, `results_lr/` | Training on right + left hand |
| `left python files/`, `mirror left/` | Copies of the final models (same as in `LPES_demo`) |

**5️⃣ Logs**

| Folder / file | What it is |
|---|---|
| `session logs/` | 33-min demo log + report, live left-hand tests, Bluetooth test |
| `dash.png` | Dashboard screenshot |

---

## 📈 From proposal to final project

<details>
<summary><b>Click to compare the proposal with the final project</b></summary>

<br/>

The original proposal is kept in [`docs/proposal.md`](docs/proposal.md).

| | Proposal | Final |
|---|---|---|
| **Gestures** | rest, shake, up-down, circle | idle, punch, throw, wave |
| **Policy** | fixed thresholds 70% / 30% | battery rule with hysteresis **+ confidence cascade** |
| **Energy** | battery level decreasing in code | simulated buffer with harvesting, fast drain, pause; energy from measured time |
| **Quantisation** | int8 for Small only | float32 and int8 for all three, timed on the board |
| **Expected result** | Large best (~92%), Small ~80% | all 0.98 in training conditions; **Large least robust** under change |
| **Evaluation** | accuracy, time, size (TBD) | bootstrap CIs, McNemar, Fisher, Pareto, simulator, live tests |
| **Output** | Serial Monitor | web dashboard (USB + Bluetooth), CSV logs, automatic analysis report |

</details>

---

## 🚧 Limitations

- **Energy is estimated** (datasheet power × measured time), not measured with a meter.
- **The energy buffer and harvesting are simulated.** There is no real capacitor or solar cell.
- **Sensing costs much more than inference:** the IMU uses about 2 mJ per window; inference uses 10–80 µJ.
- **Small dataset:** one person, few sessions. Results depend a lot on board orientation and how gestures are done.
- **No sleep modes:** the firmware busy-waits between windows.

## 🔭 Future work

- [ ] Adapt the **sensing rate**, not only the model.
- [ ] Stop the "flapping" with a wider hysteresis gap or a minimum time before switching.
- [ ] More people and sessions, and features that do not depend on orientation.
- [ ] A real harvester and a current measurement.

---

<p align="center"><sub>Low-Power Embedded Systems · University of Trento · A.Y. 2025/26</sub></p>
