Welcome to the **LUPE 2.0 DeepLabCut Model and GUIs** page 🐭

This page covers the first half of the LUPE pipeline: turning a LUPE recording into pose data. It describes the LUPE 2.0 DeepLabCut model (20 body points), the TensorFlow and PyTorch versions of it, which GPUs can run each, how to set up DeepLabCut, and how to run the model with the two LUPE GUIs (**LUPE Single-Animal** and **LUPE Multi-Chamber**). The pose CSVs it produces are the input to the [LUPE 2.0 App](https://github.com/justin05423/LUPE-2.0-App), which does the behavior classification.

> 💡 Already have DeepLabCut installed and just want the model and GUIs? Jump to [Download the model and GUIs](#-download-the-model-and-guis).

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/lupe_pipeline_overview.png" alt="LUPE pipeline overview" width="900"/>
</p>
<p align="center"><em>Figure 1: The LUPE pipeline. DeepLabCut pose estimation (this page) feeds A-SOiD and B-SOiD behavior classification in the LUPE 2.0 App.</em></p>

---

## Contents

- [The LUPE 2.0 pose model](#-the-lupe-20-pose-model)
- [TensorFlow or PyTorch: two versions of the same model](#-tensorflow-or-pytorch-two-versions-of-the-same-model)
- [Which engine can your computer run?](#-which-engine-can-your-computer-run)
- [Install DeepLabCut](#-install-deeplabcut)
- [Download the model and GUIs](#-download-the-model-and-guis)
- [LUPE Single-Animal GUI](#-lupe-single-animal-gui)
- [LUPE Multi-Chamber GUI](#-lupe-multi-chamber-gui)
- [Running the model from the DeepLabCut GUI instead](#-running-the-model-from-the-deeplabcut-gui-instead)
- [Next step: the LUPE 2.0 App](#-next-step-the-lupe-20-app)
- [Troubleshooting](#-troubleshooting)
- [References](#-references)

---

## 🧠 The LUPE 2.0 pose model

The LUPE 2.0 pose model is a DeepLabCut<sup>1,2</sup> network that tracks **20 body points** on a single mouse filmed from **below** the glass floor of the LUPE Box under infrared light. Every video is recorded the same way (same chamber, same camera height, same lighting; see the [Build page](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-Build-%F0%9F%9B%A0%EF%B8%8F-%F0%9F%A7%B0)), which is why one pre-trained model works across labs without retraining.

**Recording format the model expects**

- Basler camera, **768 x 770** (or 770 x 770) frames, recorded at 60 fps
- One mouse per video for the standard LUPE Box (the Multi-Chamber GUI below handles four-chamber recordings by cropping each chamber and running the same model)
- Black or grey coat mice (the training set does not include white mice)

**Training data**

The training set was built to expose every body point from as many vantage points as possible (running, grooming, licking, rearing, paw turn-over). Frames were taken from **70 mice** (5 mice x 2 sexes x 7 conditions, male and female C57BL/6J) across formalin (left and right hindpaw, forepaws, cheeks), capsaicin, morphine (10 mg/kg), naloxone-precipitated morphine withdrawal, and spared nerve injury (left and right, days 0, 3, 7, 21), plus habituation sessions. The current model was trained on **10,777 labeled frames** and tested on **568 held-out frames**. The DeepLabCut project is named `LUPE_MALE-CORDERLAB-2022-12-05`.

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/lupe_model_creation_process.png" alt="Process to create LUPE" width="900"/>
</p>
<p align="center"><em>Figure 2: How the model was built. (a to e) Conditions, data collection, labeling and the number of frames extracted per condition. (f, g) The DeepLabCut network and per-body-point tracking confidence. Nose and mouth confidence is lower because rearing hides them from the below-floor camera. (h, i) Downstream A-SOiD and B-SOiD classification, which happen in the LUPE 2.0 App.</em></p>

**The 20 body points**

The names in the left column are the column headers in the pose CSV (and in `utils/meta.py` of the App). Keep them exactly as they are; the App and the A-SOiD classifier look them up by name.

<table>
<tr>
<td valign="top">

| CSV name | Body point |
| --- | --- |
| `nose` | Snout |
| `mouth` | Lower jaw |
| `l_forepaw` | Left forepaw, palm |
| `l_forepaw_digit` | Left forepaw, 2nd digit |
| `r_forepaw` | Right forepaw, palm |
| `r_forepaw_digit` | Right forepaw, 2nd digit |
| `l_hindpaw` | Left hindpaw, plantar pad |
| `l_hindpaw_digit1` to `_digit5` | Left hindpaw, digits 1 to 5 |
| `r_hindpaw` | Right hindpaw, plantar pad |
| `r_hindpaw_digit1` to `_digit5` | Right hindpaw, digits 1 to 5 |
| `genitalia` | Genitalia |
| `tail_base` | Tail base |

</td>
<td valign="top" align="center">
<img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/lupe_dlc_20_bodypoints.png" alt="The 20 LUPE body points" width="340"/>
</td>
</tr>
</table>

---

## 🔥 TensorFlow or PyTorch: two versions of the same model

DeepLabCut 3 moved from TensorFlow to PyTorch, and TensorFlow support in DeepLabCut is being retired. The LUPE 2.0 model therefore exists in two versions trained on the **same 20 body points and the same labeled frames**. Both are in the Box download; you pick one on the Model step of the GUI. Everything downstream is identical: the LUPE 2.0 App reads the same CSV from either engine, so classification and LUPE-AMPS run exactly as before.

| | TensorFlow model | PyTorch model |
| --- | --- | --- |
| DeepLabCut engine | TensorFlow (DLC 2.x, up to TF 2.10) | PyTorch (DLC 3.x) |
| Model folder | `dlc-models` | `dlc-models-pytorch` |
| Config file | `config-tf.yaml` | `config-pytorch.yaml` |
| Iteration / shuffle | iteration-16, shuffle 1 | iteration-19, shuffle 2 |
| Architecture | ResNet-50 | ResNet-50 with GroupNorm |
| Training | 350,000 iterations, 95% train split | 500 epochs, 95% train split, batch 8, 250 x 250 crops |
| p-cutoff | 0.8 | 0.9 (stricter) |
| Train RMSE | 2.20 px | 1.29 px |
| Test RMSE | 2.33 px | 1.61 px |
| Test RMSE at p-cutoff | 2.14 px | 1.43 px |
| Test mAP / mAR | not reported by DLC 2.x | 99.2% / 99.5% |
| Runs on RTX 50-series GPUs | no | yes |

The PyTorch model has about **33% lower pixel error at a stricter confidence cutoff**. The gain over the previous PyTorch iteration came from targeted relabeling of bilateral licking and grooming frames. Evaluation was run in April 2026 on the `LUPE_MALE-CORDERLAB-2022-12-05` project; the full report is in the Box folder.

**Which one should I use?**

- **New installs: PyTorch.** It is the current DeepLabCut engine, it supports current GPUs, and it is the more accurate model.
- **TensorFlow** is kept for labs with an existing DLC 2.x / TensorFlow 2.10 environment on an older GPU, and for reproducing analyses that were run with it. It cannot run on RTX 50-series cards.

> 🔍 Want to see the two models on the same videos? A side-by-side comparison of TensorFlow and PyTorch outputs is in this [Box folder](https://upenn.box.com/s/a4lhlkr9ptghdfjgh3hdbzj8wx2hixwx).

---

## 🖥️ Which engine can your computer run?

Pose estimation runs on the GPU; the App does not need one. The TensorFlow model is tied to the last TensorFlow release that DeepLabCut supports (TF 2.10 on Windows, built against CUDA 11.2 and cuDNN 8.1), so it cannot use recent GPUs. Current PyTorch wheels go the other way: they support recent GPUs but have dropped the oldest ones.

| GPU | TensorFlow model (TF 2.10, CUDA 11.2) | PyTorch model (DLC 3, CUDA 12.8 wheels) |
| --- | --- | --- |
| NVIDIA GTX 10-series (Pascal) | ✅ | ⚠️ Not in the CUDA 12.8 wheels; install an older PyTorch CUDA build (for example cu118) |
| NVIDIA RTX 20-series (Turing) | ✅ | ✅ |
| NVIDIA RTX 30-series (Ampere) | ✅ | ✅ |
| NVIDIA RTX 40-series (Ada) | ⚠️ Not officially supported by TF 2.10; usually runs through just-in-time compilation with a slow first analysis | ✅ |
| NVIDIA RTX 50-series (Blackwell) | ❌ Hangs or crashes on the first analysis | ✅ Requires NVIDIA driver 570 or newer and a CUDA 12.8 (or newer) PyTorch build |
| Apple Silicon Mac | ❌ | ✅ PyTorch uses the Metal (MPS) backend; slower than an NVIDIA GPU |
| No NVIDIA GPU (CPU only) | ⚠️ Works but very slow | ⚠️ Works but very slow |

Check what you have before installing anything:

```
nvidia-smi
```

The first line shows the driver version; the table lists the GPU. If the command is not recognized, install or update the NVIDIA driver from [nvidia.com/drivers](https://www.nvidia.com/drivers) (choose *Custom* and *Perform a clean installation*), reboot, and run it again. GPU support in both frameworks changes with each release, so treat this table as a guide and confirm against the [DeepLabCut installation page](https://deeplabcut.github.io/DeepLabCut/docs/installation.html) and the [PyTorch install selector](https://pytorch.org/get-started/locally/) for the versions you are installing.

---

## 🛠️ Install DeepLabCut

The authoritative instructions are DeepLabCut's own: [**DeepLabCut installation guide**](https://deeplabcut.github.io/DeepLabCut/docs/installation.html). Follow that page for anything not covered here (Linux, Docker, conda environment files). What follows is the route that works for the LUPE model, with the settings that matter called out. Use [Anaconda](https://www.anaconda.com/products/distribution) (or Miniconda) and run every command in **Anaconda Prompt** (Windows) or a terminal (Mac/Linux).

> ⚠️ Conda environments belong to the login that created them. On a shared lab computer, each user creates the environment once under their own login.

### Option A: PyTorch engine (recommended)

1. **Check the NVIDIA driver** with `nvidia-smi` (driver 570 or newer for RTX 50-series; newer is fine for any card). Mac users skip this step.
2. **Create the environment and install PyTorch.** Run one line at a time and answer `y` when asked:
   ```
   conda create -n deeplabcut python=3.12
   conda activate deeplabcut
   pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
   ```
   The PyTorch download is about 3 GB and includes the CUDA runtime; do not install the CUDA Toolkit or cuDNN separately. On a Mac, use plain `pip install torch torchvision`. If your GPU needs a different CUDA build (see the table above), pick it on the [PyTorch install selector](https://pytorch.org/get-started/locally/).
3. **Verify GPU access:**
   ```
   python -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"
   ```
   You want a version ending in `+cu128` (or the build you chose), `True`, and your GPU's name. `False` means the driver is missing or too old, or the CPU-only build was installed; fix that before continuing. On a Mac, check `torch.backends.mps.is_available()` instead.
4. **Install DeepLabCut with its GUI:**
   ```
   pip install --no-cache-dir "deeplabcut[gui]==3.0.1"
   ```
   Afterwards run `pip list | findstr torch` (Mac/Linux: `pip list | grep torch`) and confirm the torch version still ends in `+cu128`. If a dependency swapped in the CPU build, run `pip install --force-reinstall torch torchvision --index-url https://download.pytorch.org/whl/cu128`.
5. **Test the DeepLabCut GUI once:** `python -m deeplabcut`. The first launch can take a minute. You do not need the DLC GUI to run the LUPE model (the LUPE GUIs below do that), but it confirms the install.

The LUPE 2.0 PyTorch model was trained and validated with DeepLabCut 3.0.1, PyTorch 2.11 and CUDA 12.8 on a Windows workstation with an RTX 5080.

### Option B: TensorFlow engine (legacy)

Only for an older NVIDIA GPU (see the table) or to reproduce an analysis run with the TensorFlow model. Follow the TensorFlow section of the [DeepLabCut installation guide](https://deeplabcut.github.io/DeepLabCut/docs/installation.html) and its CUDA compatibility notes. The combination that works for the LUPE TensorFlow model is **Python 3.10, TensorFlow 2.10, CUDA Toolkit 11.2, cuDNN 8.1** and `pip install "deeplabcut[gui,tf]"`. Note that TensorFlow 2.10 is the last version with native GPU support on Windows, and the CUDA/cuDNN versions must match it exactly. Verify with:

```
python -c "import tensorflow as tf; print(tf.__version__); print(tf.config.list_physical_devices('GPU'))"
```

An empty list means TensorFlow cannot see the GPU.

### Two engines, two environments

The LUPE GUIs run whichever engine the environment they are launched in can run. If you keep both, make two conda environments (for example `deeplabcut` for PyTorch and `dlc-tf` for TensorFlow) and choose the matching one when the launcher asks.

---

## 📥 Download the model and GUIs

Download the **LUPE 2.0 DLC Model** folder from Box: 👉 [**LUPE_MALE-CORDERLAB-2022-12-05**](https://upenn.box.com/s/av3i14c64rj6zls9lz6pda0it5b5q7f3)

It contains the DeepLabCut project (both engines) and the LUPE GUIs. Place the whole folder somewhere short and stable. On a shared Windows computer we recommend `C:\LUPE_MALE-CORDERLAB-2022-12-05` (directly on `C:`, not inside a user folder, so every login shares it; give *Users* the *Modify* permission on the folder, because DeepLabCut writes into it when it loads the project).

```
LUPE_MALE-CORDERLAB-2022-12-05\
    launch_singleanimal_lupe_gui.bat   double-click to open LUPE Single-Animal
    launch_multichamber_lupe_gui.bat   double-click to open LUPE Multi-Chamber
    config-tf.yaml                     DeepLabCut config for the TensorFlow model
    config-pytorch.yaml                DeepLabCut config for the PyTorch model
    dlc-models\                        TensorFlow model (iteration-16, shuffle 1)
    dlc-models-pytorch\                PyTorch model (iteration-19, shuffle 2)
    evaluation-results\                 evaluation output for each engine
    evaluation-results-pytorch\
    training-datasets\
    LUPE_DLC_Apps\
        lupe_mc_core.py                shared logic for both GUIs (holds the version number)
        logos\
        LUPE_Singleanimal_README.md
        LUPE_Multichamber_README.md
        singleanimal\lupe_singleanimal_gui.py  (and its CHANGELOG)
        multichamber\lupe_multichamber_gui.py  (and its CHANGELOG)
```

If the download is slow, the only model folder you need is the one for the engine you will use. Keep your **videos outside** this folder (for example `C:\LUPE_Videos\<your name>\<experiment>\`); DeepLabCut writes its outputs next to each video. If videos are on a USB drive, copy them to the internal drive first.

> The GUIs are at version 0.8.2 (September 2026). Each GUI's README and CHANGELOG in `LUPE_DLC_Apps` are the detailed reference; this page is the overview.

**What the GUIs do for you.** Both wrap DeepLabCut's `analyze_videos` with the settings the LUPE model was validated with, so you never have to remember them: the correct config file and shuffle for the engine, dynamic cropping on, batch size 1, CSV output on. They also fix `project_path` in the config file when the folder has been moved (as the DeepLabCut GUI does), check that the environment can run the chosen engine, keep a record of every run (`experiment.json` and `experiment.txt` in each video folder), and resume where they stopped.

---

## 🐭 LUPE Single-Animal GUI

For standard LUPE Box recordings: one mouse per video. Outputs land beside each video under DeepLabCut's own file names, exactly as the DeepLabCut GUI would write them, so they go straight into the LUPE 2.0 App.

**Launch:** double-click `launch_singleanimal_lupe_gui.bat`. It lists your conda environments and asks which one to use (Enter accepts the last one). Pick the PyTorch environment for the PyTorch model or the TensorFlow environment for the TensorFlow model. The window opens on top of a black console window; keep both open, DeepLabCut's own progress bars print in the console.

<!-- Screenshot of the Single-Animal window could go here -->

**Steps**

1. **Model.** Choose the engine. The GUI picks `config-pytorch.yaml` or `config-tf.yaml`, finds the matching model folder and snapshot, and confirms the environment can run it. An engine the current environment cannot run is greyed out. If the config does not match the LUPE pairing (TensorFlow = iteration-16 / shuffle 1, PyTorch = iteration-19 / shuffle 2) the check fails and tells you why.
2. **Videos.** *Add folder* for each folder of recordings (mp4, avi or mov). Every video is ticked by default; untick any you do not want. Videos with a non-standard frame size are shown in amber (they still run). Videos that already have DLC outputs beside them are marked *analyzed* and skipped. An optional run-notes line is saved into the folder's record.
3. **DLC Analysis.** Leave the defaults unless you have a reason not to:
   - *Dynamic cropping* **on** (default). DLC crops around the mouse and follows it; this is how the LUPE model and the A-SOiD classifier were built and validated. DLC requires batch size 1 while it is on.
   - *Batch size* is locked at 1 with dynamic cropping on.
   - *Save results as CSV* **on** (default). The H5 is always written; the CSV is what the App reads.

   Press *Start*. Videos run one at a time behind a single progress bar; the log shows each video's frame count, wall time and frames per second. *Stop after current video* stops cleanly between videos, and pressing *Start* again resumes.
4. **Labeled videos** (optional). Renders a copy of each video with the 20 points drawn on it for visual QC, into a `labeled_videos` subfolder. Useful the first time you run a new batch or a new engine.

**What you get, next to each video**

```
<video>.mp4                                  original, never modified
<video>DLC_<scorer>.h5                       pose data
<video>DLC_<scorer>.csv                      the same as CSV: this is the App's input
<video>DLC_<scorer>_meta.pickle              DLC run metadata
experiment.json / experiment.txt             record of the run (settings, time and fps per video)
labeled_videos\<video>DLC_<scorer>_labeled.mp4
```

The `<scorer>` part (for example `DLC_resnet50_LUPE_MALEDec5shuffle1_350000` for the TensorFlow model) is assigned by DeepLabCut from the engine, iteration and snapshot, and is recorded in `experiment.json`.

**Speed.** With dynamic cropping on, expect roughly 15 frames per second on TensorFlow 2.10 with an older GPU and around 100 frames per second on an RTX 5080 with PyTorch. The rate climbs during the first seconds while the GPU warms up. For large batches on a fast GPU, video decoding on the CPU is the limit; running two instances of the GUI at once on different folders gives about 40% more total throughput, a third adds little.

---

## 🐭🐭🐭🐭 LUPE Multi-Chamber GUI

For four-chamber LUPE recordings: four mice in one 768 x 770 frame. The GUI crops each chamber out of the frame and runs the **same single-animal LUPE 2.0 model** on each crop. It is not a DeepLabCut multi-animal project, and it needs no different model.

**Launch:** double-click `launch_multichamber_lupe_gui.bat` and choose the environment as above.

<details>
<summary><b>📸 Screenshots: what the Multi-Chamber GUI looks like (click to expand)</b></summary>
<br/>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/mc_crop_layout.png" alt="Four-chamber frame with the four crop boxes" width="600"/>
</p>
<p align="center"><em>The four chambers in one 768 x 770 frame and the default crop boxes. Crops are given as [x1, x2, y1, y2]: (x1, y1) is the top-left corner and (x2, y2) the bottom-right, with pixels counted from the top-left of the frame. Adjacent boxes overlap slightly (for example y 385 to 405) so a mouse sitting on a divider is not cut off.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/mc_step_crops_and_animals.png" alt="Crops and animals step" width="900"/>
</p>
<p align="center"><em>Crops and animals. Type the four mouse IDs (each chamber has its own color, used in every output filename), then step through the videos. Each shows a random frame with the crop boxes; drag an edge or corner to resize, drag inside to move, or type the numbers. "Keep for this video" saves the crops; "Carry these crops forward" applies them to all later videos in the folder.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/mc_step_model_check.png" alt="Model check step" width="900"/>
</p>
<p align="center"><em>Model check. The top pane shows what the config file resolves to (engine, iteration, shuffle, snapshot) and every model found under the model folders. The list below must be all PASS before analysis: DeepLabCut importable, config found, environment can run the config's engine, GPU visible, model resolved, videos readable, frame size is a LUPE standard, mouse IDs valid. The bottom-left corner of the window always shows the environment, DLC version and which engines can see a GPU.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/mc_step_dlc_analysis.png" alt="DLC Analysis step" width="900"/>
</p>
<p align="center"><em>DLC Analysis. One progress bar counts chamber analyses across all folders. The log shows each chamber's crop, the source video and the renamed output (MouseID_chamber_video). DLC's own frame-by-frame progress prints in the console window behind the GUI.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/mc_step_labeled_videos.png" alt="Labeled videos step" width="900"/>
</p>
<p align="center"><em>Labeled videos (optional). Pick which video and chamber pairs to render; one per chamber is usually enough for QC. "Show cropped chamber only" renders just the crop rather than the full frame.</em></p>

> Screenshots are from an earlier build (v0.5.5, TensorFlow engine), in which the Model check came after the Crops step. In the current version the Model step is first and the steps are numbered as listed above; the panes themselves are the same.

</details>


**Steps**

1. **Model.** Same as the Single-Animal GUI.
2. **Videos.** *Add folder* for every folder of four-chamber MP4s. Each folder keeps its own mouse IDs, run record and outputs, and can reload a previous `experiment.json`.
3. **Crops and animals.** For each folder, type the four mouse IDs (letters, numbers, hyphens and underscores; IDs must differ between chambers), then step through the videos and adjust the four crop rectangles on a random frame. *Carry forward* copies one video's crops to all later videos in the same folder. The Folder dropdown shows which folders still need IDs or crop review.
4. **DLC Analysis.** Runs folder by folder; one progress bar counts chamber analyses across all folders. *Stop after current batch* stops cleanly; rerunning skips every (video, chamber) pair whose outputs already exist.
5. **Labeled videos** (optional), listed per folder.

**What you get, in each folder**

```
basler_recordings\
    experiment.json / experiment.txt
    DLC_cropped_outputs\
        <MouseID>_<chamber>_<video>.h5 / .csv / _meta.pickle
        labeled_videos\<MouseID>_<chamber>_<video>_labeled.mp4
        _dlc_work\        temporary, only present while a job is running
```

Every output file name starts with the mouse ID, so the CSVs can be uploaded to the App and assigned to groups without renaming.

---

## 🔧 Running the model from the DeepLabCut GUI instead

The LUPE GUIs are the recommended route, but the model is a normal DeepLabCut project and runs from DeepLabCut's own GUI (`conda activate deeplabcut` then `python -m deeplabcut`). Load the config file for your engine (`config-pytorch.yaml` or `config-tf.yaml`; if your copy has only a `config.yaml`, its `iteration:` line tells you which it is: 19 is PyTorch, 16 is TensorFlow), go to *Analyze Videos*, and set **every one** of these:

| Setting | PyTorch | TensorFlow |
| --- | --- | --- |
| Shuffle | **2** (the default of 1 fails: "Couldn't find any shuffles") | 1 |
| Trainingset index | 0 | 0 |
| Dynamic cropping | **on** | **on** |
| Save results as CSV | **on** | **on** |
| Use all bodyparts | selected | selected |

Then *Select videos* and *Analyze Videos*. Progress prints in the Anaconda Prompt behind the GUI.

---

## ➡️ Next step: the LUPE 2.0 App

Take the pose CSVs (one per video, or one per mouse and chamber from the Multi-Chamber GUI) into the LUPE 2.0 App's *Preprocessing Workflow* tab. The App runs on CPU, so it can live on a different computer from the GPU workstation. On the Preprocessing tab, also set the **recording frame rate** for the project; cameras configured by frame interval often run slightly faster than their nominal 60 fps (one frame every 16 ms is 62.5 fps), and every time-based metric depends on the value you enter.

- Install the App: [README](https://github.com/justin05423/LUPE-2.0-App#local-installation--app-start-guide)
- Use the App: [LUPE 2.0 App Walkthrough 🚀](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-App-Walkthrough--%F0%9F%9A%80)

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/dlc/lupe_workflow_video_to_amps.png" alt="The LUPE workflow, from video to AMPS" width="900"/>
</p>
<p align="center"><em>Figure 3: The full LUPE workflow with time estimates. Pose tracking (step 2) is this page; steps 3 to 5 happen in the LUPE 2.0 App. Times marked * are estimates. The DLC time was measured with the PyTorch model on an RTX 5080 (about 100 frames per second on 30-min videos); with the TensorFlow model on an older GPU at about 15 frames per second, a 30-min video takes closer to 2 hours.</em></p>

---

## 🧯 Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| Launcher says *Could not find conda* | Conda is installed somewhere the launcher does not look. Open Anaconda Prompt, `cd` to the model folder and run the `.bat` from there, or add your conda folder to the list at the top of the `.bat` file. |
| An engine is greyed out on the Model step | The environment you launched in cannot run that engine. Close the window and relaunch, choosing the other environment (`launch_..._gui.bat choose` forces the menu). |
| Model check fails: config does not match the LUPE pairing | The wrong config file is selected for the engine (for example `config.yaml` with `iteration: 16` while PyTorch is chosen). Use *change* on the Model step to pick `config-pytorch.yaml` or `config-tf.yaml`. The GUI does not rewrite `iteration` for you. |
| GUI reports it corrected `project_path` | Normal after moving or downloading the folder. Only that line is changed, as the DeepLabCut GUI does. |
| `torch.cuda.is_available()` prints `False` | NVIDIA driver missing or older than 570, or the CPU-only PyTorch build was installed. Fix the driver, then rerun the `pip install torch ...` line with the cu128 index. |
| After installing DeepLabCut the torch version no longer ends in `+cu128` | A dependency swapped in the CPU build. `pip install --force-reinstall torch torchvision --index-url https://download.pytorch.org/whl/cu128` |
| `pip install` fails with *Permission denied ... pip\cache\wheels* | The pip cache is locked by another account. Run `pip cache purge`, then repeat the install with `--no-cache-dir`. |
| DLC GUI: *Couldn't find any shuffles with trainingsetindex=0, shuffle=1* | Shuffle is set to 1 with the PyTorch model. Set it to 2. |
| DLC GUI warning on load: *Could not read shuffle metadata for shuffle=1 ... Known shuffles: [(0.95, 2)]* | Harmless. The DLC GUI checks its default shuffle before you change it. |
| *Dynamic cropping can only be used with batch size 1* | `batch_size` in the config file was changed. Set it back to 1. |
| A video is marked *analyzed* and skipped | Outputs for that video and model already sit beside it. Delete or move the old `.h5` / `.csv` / `.pickle` to rerun it. |
| DLC reports out of memory | Reduce the batch size (only possible with dynamic cropping off), or close other GPU programs. |
| Analysis much slower than expected | Run `nvidia-smi` during the job. GPU memory above about 6 GB means dynamic cropping is off; turn it back on. Videos on a USB drive: copy them to the internal drive. |
| The launcher installed *customtkinter* on first run | Normal. The GUI needs `customtkinter` and `pillow`, which it adds to the environment once. |
| No progress bar in the GUI while a job runs | Look at the black console window behind it; DeepLabCut prints its progress there. Keep both windows open. |

Still stuck? Open an [issue](https://github.com/justin05423/LUPE-2.0-App/issues) on the repository with the text from the console window and the `experiment.txt` from the run.

---

## 📚 References

1. [Oswell CS\*, Rogers SA\*, James JG\*, McCall NM, Hsu AI, Salimando GJ, et al., Yttri EA, Corder G. Mimicking opioid analgesia in cortical pain circuits. Nature (2025). doi: 10.1038/s41586-025-09908-w](https://www.nature.com/articles/s41586-025-09908-w) (\*co-first authors)
2. [Mathis A, Mamidanna P, Cury KM, Abe T, Murthy VN, Mathis MW, Bethge M. DeepLabCut: markerless pose estimation of user-defined body parts with deep learning. Nat Neurosci. 2018;21(9):1281-1289. doi: 10.1038/s41593-018-0209-y](https://www.nature.com/articles/s41593-018-0209-y)
3. [Nath T, Mathis A, Chen AC, Patel A, Bethge M, Mathis MW. Using DeepLabCut for 3D markerless pose estimation across species and behaviors. Nat Protoc. 2019;14(7):2152-2176. doi: 10.1038/s41596-019-0176-0](https://doi.org/10.1038/s41596-019-0176-0)
4. [Tillmann JF, Hsu AI, Schwarz MK, Yttri EA. A-SOiD, an active-learning platform for expert-guided, data-efficient discovery of behavior. Nat Methods. 2024;21(4):703-711. doi: 10.1038/s41592-024-02200-1](https://www.nature.com/articles/s41592-024-02200-1)
5. [Hsu AI, Yttri EA. B-SOiD, an open-source unsupervised algorithm for identification and fast prediction of behaviors. Nat Commun. 2021;12:5188. doi: 10.1038/s41467-021-25420-x](https://www.nature.com/articles/s41467-021-25420-x)
6. [DeepLabCut documentation and installation guide](https://deeplabcut.github.io/DeepLabCut/docs/installation.html)
7. [PyTorch: Get Started (install selector for CUDA builds)](https://pytorch.org/get-started/locally/)
