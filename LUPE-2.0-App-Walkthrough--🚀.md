Welcome to the **LUPE 2.0 App Walkthrough** 🚀

This guide walks through every tab of the LUPE 2.0 App, from loading your LUPE-DeepLabCut pose files to running the analysis pipeline and the LUPE-AMPS pain-state model. Whether you're a first-time user or need a refresher, follow along with the instructions and screenshots below.

> 🔬 Prefer notebooks over a GUI? The full analysis pipeline is also available as reproducible Jupyter notebooks in the [LUPE 2.0 Analysis Package](https://github.com/justin05423/LUPE-2.0-AnalysisPackage).

---

## ✅ Before You Start

- **Install and launch the app** following the [Local Installation & App Start Guide](https://github.com/justin05423/LUPE-2.0-App/tree/main?tab=readme-ov-file#local-installation--app-start-guide). The one-click launchers (`RunOS_LUPE.command`, `RunWin_LUPE.bat`, `RunLinux_LUPE.sh`) are the easiest way to open it.
- **Confirm the classifier model is in place.** The app looks for `model/model.pkl` (or `model/model`) on startup. If it is missing you will see a red *"No model file found"* error in the sidebar. Download the LUPE 2.0 A-SOiD model from the README and place it in the `model/` folder.
- **Have your LUPE-DLC output ready.** The app takes the `.csv` pose files produced by the LUPE 2.0 DeepLabCut model. Recordings are assumed to be **60 fps**, and time-based analyses (minutes, bouts/min, bout durations in seconds) rely on that.

The app has four tabs across the top:

| Tab | What it does |
| --- | --- |
| **Home** | Model description and example clips of each of the six LUPE behaviors |
| **Preprocessing Workflow** | Create or load a project, upload pose files, run Steps 1 to 3 |
| **Analysis Pipeline** | Run any of the 11 behavior analyses on a preprocessed project |
| **LUPE-AMPS** | Run the Affective-Motivational Pain Scale model on hindpaw-injury data |

The six behaviors LUPE classifies are: **still, walking, rearing, grooming, licking hindpaw L, licking hindpaw R**.

---

## 🛠 Try the Demo Data

Want to trial-run the pipeline before using your own data? Two options:

- 📥 **Raw LUPE-DLC pose files** (run the full preprocessing pipeline yourself): [Download here](https://upenn.box.com/s/a05itruolxs6z9efy2f22xznzex1ydw0)
- 📦 **Already-preprocessed demo projects** (skip straight to Analysis or LUPE-AMPS): [Download here](https://upenn.box.com/s/v3znq5d6373fx65pkw7u1ielkwe3na6w), then drop the project folders into `LUPE-2.0-App/LUPEAPP_processed_dataset/`. They will appear in the project dropdown on next launch.

| Demo project | Groups | Conditions | Use it for |
| --- | --- | --- | --- |
| `demo_FormalinResponse` | Combined | Control, 1Per Formalin, 5Per Formalin | Analysis Pipeline |
| `demo_LUPEAMPS_FormalinMorphine` | Female, Male | Group1_0mgkg, Group2_0.5mgkg, Group3_1.0mgkg, Group4_5mgkg, Group5_10mgkg | LUPE-AMPS |

Both demos are LUPE-collected formalin experiments in C57BL/6 mice; the LUPE-AMPS demo adds a morphine dose response.

---

## 📌 Table of Contents

- [1️⃣ Setting Up Your Project](#1%EF%B8%8F%E2%83%A3-setting-up-your-project)
- [2️⃣ Checkpoint and Step 1: Preprocess Data](#2%EF%B8%8F%E2%83%A3-checkpoint-and-step-1-preprocess-data)
- [3️⃣ Step 2: Extract Features](#3%EF%B8%8F%E2%83%A3-step-2-extract-features)
- [4️⃣ Step 3: Predict Behaviors](#4%EF%B8%8F%E2%83%A3-step-3-predict-behaviors)
- [5️⃣ Analysis Pipeline](#5%EF%B8%8F%E2%83%A3-analysis-pipeline)
  - [Analysis reference](#analysis-reference)
  - [Analyses with extra inputs](#analyses-with-extra-inputs)
- [6️⃣ LUPE-AMPS: Pain State Analysis](#6%EF%B8%8F%E2%83%A3-lupe-amps-pain-state-analysis)
- [🔄 Reloading a Project You Already Processed](#-reloading-a-project-you-already-processed)
- [📂 Where Your Files Live](#-where-your-files-live)
- [💡 Pro Tips and Troubleshooting](#-pro-tips-and-troubleshooting)

---

### 1️⃣ Setting Up Your Project

> 1. Open the **Preprocessing Workflow** tab (this is the default tab on launch).
> 2. In the **"Select an existing project or create a new one"** dropdown, choose **➕ Create New Project…**
> 3. Type a name in **"Enter Project Name"**.
>    💡 Avoid spaces in the project name. Use underscores instead (e.g. `Formalin_Test_01`). The name becomes a folder and file prefix on disk.
> 4. In the **left sidebar**, set up your experimental design:
>    - **Configure Groups**: set the number of groups (1 to 10) and name each one (e.g. `Male`, `Female`).
>    - **Configure Conditions**: set the number of conditions (1 to 10) and name each one (e.g. `Control`, `Formalin`).
>    - Every group gets every condition, so the sidebar will show one upload box per group × condition combination.
>    💡 Keep group and condition names short and space-free too; they are used in output folder names.
> 5. Under **Upload Files**, drag and drop the **LUPE-DLC `.csv` files** into the matching group/condition box. Multiple files per box are fine. Each uploaded file list is shown below its box so you can double-check placement.

**Walkthrough Snapshot - Naming Project, Groups, and Conditions**

![1 Setting Up Your Project](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/1%20Preprocessing_NameProjectGroupsConditions.png)

### 2️⃣ Checkpoint and Step 1: Preprocess Data

Once a project name is entered, the main panel shows a **Workflow Progress** tracker with three lines (Step 1, Step 2, Step 3), each marked *Pending ⏳* or *Completed ✅*. The app only ever shows you the next step that needs to run.

> 1. Under **📋 Checkpoint!: Confirm Your Uploaded Files Dictionary**, review the printed dictionary. It is nested as `{group: {condition: [files]}}`. Make sure every file is under the right group and condition before continuing.
> 2. Click **Run Preprocessing Step 1**.
>    This reads every uploaded pose file and stores the raw pose data for the whole project in one place.
> 3. Runtime depends on how many files you loaded. A project of about 30 CSVs usually finishes in **under 5 minutes**.
> 4. When it finishes, the app creates `LUPEAPP_processed_dataset/<project>/` containing:
>    - `raw_data_<project>.pkl` (all pose data)
>    - `project_info_<project>.txt` (your groups, conditions, and which file went where)
>    💡 The project now appears in the **Select an existing project** dropdown, and the app will auto-fill your groups and conditions from `project_info_<project>.txt` whenever you reload it (see [Reloading a Project](#-reloading-a-project-you-already-processed)).

**Walkthrough Snapshot - Reviewing Uploaded Files & Starting Step 1**

![2 Reviewing Uploaded Files & Beginning Step 1](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/2%20Preprocessing_CheckFileDataDirectory_BeginStep1.png)

**Walkthrough Snapshot - Loading an Existing Project**

![Loading an existing project](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/3%20Preprocessing_Load%20Existing%20Project.png)

### 3️⃣ Step 2: Extract Features

> 1. Once Step 1 shows *Completed ✅*, click **Run Preprocessing Step 2**.
> 2. This step turns the raw pose trajectories into the kinematic features (distances, angles, speeds, binned at 60 fps) that the LUPE classifier was trained on.
> 3. **This is the longest step.** For a modest project expect **5 to 15 minutes**; larger projects take proportionally longer. Leave the browser tab open.
> 4. On completion you will see *"Step 2 completed! Features saved at …"* and a new file `binned_features_<project>.pkl` in the project folder. If the page does not advance on its own, click **Continue to Step 3** or simply re-select the project from the dropdown.

**Walkthrough Snapshot - Running Step 2 - Extract Features**

![3 Preprocess Features Directory](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/3%20Preprocessing_Step2ExtractFeatures.png)

**Walkthrough Snapshot - Step 2 Extraction Complete**

![Step 2 - Extraction Complete](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/4%20Preprocessing_Step2ExtractFeatures_Complete.png)

### 4️⃣ Step 3: Predict Behaviors

> 1. Once Step 2 shows *Completed ✅*, click **Run Preprocessing Step 3**.
> 2. The pre-trained LUPE A-SOiD classifier assigns one of the six behaviors to every frame of every recording.
> 3. This step is fast relative to Step 2. On completion the app writes `behaviors_<project>.pkl` and the tracker reads **"All preprocessing steps are complete! 🚀"**.
> 4. You are now ready for the **Analysis Pipeline** tab.

**Walkthrough Snapshot - Finishing Step 3 - Predict Behaviors**

![4 Preprocess Behavior Directory](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/5%20Preprocessing_Step3PredictBehaviors.png)

---

### 5️⃣ Analysis Pipeline

> 1. Open the **Analysis Pipeline** tab. The app uses whichever project is currently selected in the Preprocessing Workflow tab; if none is selected you will be prompted to go back and choose one.
> 2. Under **Select Groups and Conditions**, choose the groups and conditions to include. These lists come from the sidebar, so if something is missing, add it there.
> 3. Pick an analysis from the **Select Analysis** list. An info box below the list describes exactly what that analysis computes and what files it writes.
> 4. Fill in any extra inputs the analysis needs (see [Analyses with extra inputs](#analyses-with-extra-inputs)).
> 5. Click **Run Analysis**. Most analyses finish in seconds to a couple of minutes depending on project size. Figures render in the app when done.
> 6. Every analysis writes its results under `LUPEAPP_processed_dataset/<project>/figures/` in a subfolder named for the analysis. Outputs include:
>    - **SVG + PNG** versions of every figure
>    - **CSV** files with the group/condition-level data behind each figure
>    - A **`per_mouse/`** folder with one CSV per animal
>    - A **`summary_across_mice_<group>-<condition>.csv`** with mean, SD, SEM, median, min, max (and n) across animals

**Walkthrough Snapshot - Quick Setup for Analysis**

![Step 5 - Analysis Quick Setup](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/6%20Analysis_QuickSetUp.png)

**Walkthrough Snapshot - Selecting an Analysis Type**

![Step 5 - Selecting Analysis](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/7%20Select%20Analysis.png)

<!-- TODO: retake "7 Select Analysis.png" so it shows all 11 analyses plus the description info box -->

#### Analysis reference

| Analysis | What you get | Extra inputs | Prerequisite |
| --- | --- | --- | --- |
| **Behavior Binned-Ratio Timeline** | Fraction of frames in each behavior per time bin, mean ± SEM across mice, one plot per group | Bin size in minutes | none |
| **Distance Traveled Heatmaps** | 2D position heatmap from the tail-base trajectory per group/condition; total distance, distance/min, and speed descriptives | none | none |
| **Behavior CSV Classification** | Raw per-frame and per-second behavior labels exported as CSV for every file, plus a per-mouse summary | none | none (but required by three other analyses) |
| **Behavior Bout Counts** | Bouts per behavior, normalized to bouts/min, as horizontal bar charts (mean ± SD) | none | none |
| **Behavior Bout Durations** | Per-bout duration distributions as boxplots (plus a log-scale copy) and a mean-duration bar chart | none | none |
| **Behavior Location** | Where in the arena each behavior happens, as a density heatmap per behavior with the arena outline | Optional per-animal images | none |
| **Behavior Total Frames** | Percent of total frames in each behavior, pooled per group/condition, as donut charts | none | none |
| **Behavior Transitions** | Behavior → behavior transition probability matrices (self-transitions zeroed, row-normalized) as heatmaps | Optional per-animal heatmaps | none |
| **Behavior Timepoint Comparison** | Fraction time, total frames, bout count, bouts/min, and mean bout duration for each behavior inside user-defined time windows | 2 to 10 contiguous time windows | **Behavior CSV Classification** |
| **Behavior Kinematx** | Frame-to-frame displacement (pixels/frame) of a chosen body part during each behavior, binned into a 10-bin probability distribution and plotted as one heatmap per condition | One group, conditions, body part | none |
| **Behavior Binned Mouse Screening** | One mice × time (frames per minute) heatmap per behavior for every group/condition, with an in-app viewer | Y-axis label length, optional fixed colour maximum | **Behavior CSV Classification** |

💡 **Run Behavior CSV Classification first** if you plan to use Timepoint Comparison, Binned Mouse Screening, or LUPE-AMPS. All three read the per-frame CSVs it writes to `figures/behaviors_csv_raw-classification/`.

#### Analyses with extra inputs

##### *Behavior Binned-Ratio Timeline*

- Enter the **time bin size in minutes** (1 to 60).
- The output shows the percentage of each bin occupied by each behavior, across the recording.

**Walkthrough Snapshot - Behavior Binned-Ratio Timeline Input**

![Behavior Binned-Ratio Timeline](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/Input1%20Behavior%20Binned-Ratio%20Timeline.png)

##### *Behavior Timepoint Comparison*

- Set **how many time windows** you want to compare (2 to 10).
- For each window, enter a **Start (min)** and **End (min)**.
- Windows must be **contiguous**: each one starts where the previous one ends. For a 30-minute recording, `0-10, 10-20, 20-30` is valid; `0-10, 11-30` is not, and the app will show an error until you fix it.
- Windows are treated as start-inclusive and end-exclusive, so a frame at exactly minute 10 belongs to the `10-20` window.
- The app confirms with *"Time ranges set: …"* once all windows are valid.

**Walkthrough Snapshot - Behavior Timepoint Comparison Input**

![Behavior Timepoint Comparison](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/Input2%20Behavior%20Timepoint%20Comparison.png)

<!-- TODO: retake this screenshot; the inputs are now Start/End number fields per window, not a text box -->

##### *Behavior Kinematx*

- Select **one group** (this analysis runs on a single group at a time).
- Select the **conditions** within that group to compare.
- Select the **body part** of interest from the 20 LUPE keypoints (nose, mouth, forepaws and digits, hindpaws and digits, genitalia, tail base).
- The output is one heatmap per condition: rows are the six behaviors, columns are displacement bins (pixels/frame), and colour is the probability that a bout of that behavior falls in that bin. A body part that barely moves during a behavior lights up in the leftmost bins; fast movement pushes probability to the right. Pooled and per-file CSVs are saved alongside.

**Example Output - Behavior Kinematx, left hindpaw, formalin demo**

![Behavior Kinematx example output](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/Output%20Behavior%20Kinematx%20l_hindpaw.png)

<!-- TODO: add avg_displacement_heatmap.png to demo_app/ under this name (or update the link) -->

**Walkthrough Snapshot - Behavior Kinematx Input**

![Behavior Kinematx](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/Input3%20Behavior%20Kinematx.png)

##### *Behavior Location* and *Behavior Transitions*

- Both have a single checkbox to **also generate one image per animal** (a six-panel location figure, or a transition heatmap, respectively). Leave it unchecked for large projects unless you need per-animal figures; it can produce many files.

##### *Behavior Binned Mouse Screening*

- **Max characters of the file name on the y-axis**: trims long file names on the heatmap (default 40). Full names are always kept in the CSVs and in `mouse_id_key.csv`.
- **Set a fixed maximum for heatmaps**: tick this to lock the colour scale to a value (1000, 2000, or 3000 frames/min are good defaults) so heatmaps are comparable across projects. If left unticked, each behavior uses one shared maximum across all selected conditions.
- After running, a **View Heatmaps** panel appears. Pick a group and condition to browse the six behavior heatmaps without re-running the analysis.

<!-- TODO: add screenshot of the Binned Mouse Screening inputs and the View Heatmaps panel -->

---

### 6️⃣ LUPE-AMPS: Pain State Analysis

**LUPE-AMPS** (Affective-Motivational Pain Scale) is the fourth tab. It takes LUPE behavior classifications and maps them onto latent behavioral states, then summarizes those states into a single pain index. The model is described and validated in [Oswell, Rogers, James et al., *Nature* 2025](https://www.nature.com/articles/s41586-025-09908-w).

**How it works**

Licking is sparse but pain is continuous. Rather than scoring any single behavior, AMPS infers the animal's latent state from how behaviors follow one another:

1. **Six behaviors per frame** (still, walk, rear, groom, lick L, lick R), downsampled from 60 Hz to 20 Hz.
2. **Sliding windows**: 30-s windows stepping every 10 s, per animal.
3. **Transition matrix** per window: a 6 × 6 matrix of behavior-to-behavior probabilities, flattened to 36 numbers.
4. **Nearest stored state**: each window is assigned to whichever of six k-means centroids (stored in `panpainmodel30.mat`) is closest by Euclidean distance.
5. **State occupancy**: the fraction of the session spent in each of the six states.
6. **Projection onto stored PC axes** (`pain_scale_params.mat`): the six occupancies are projected onto principal components fit on uninjured, formalin, and capsaicin mice with no morphine. The **PC2 score is the AMPS pain scale**; PC1 is a general behavior scale.

The centroids and PC axes are fit once and never refit. Every new cohort is projected onto the same axes, which is what makes scores comparable across experiments.

**What the six states mean** (from the paper's acute-injury data)

| State | Label | Notes |
| --- | --- | --- |
| 1 | Pain-suppressed | Still, walk, rear, groom; the uninjured default. Drops after injury. |
| 2, 5 | Non-pain | Do not track injury. |
| 3, 4 | Pain-enhanced | Include injured-paw licking; rise with formalin and capsaicin. |
| 6 | Non-pain (acute) / Pain (SNI) | Behaves as a pain state in the chronic SNI model. The app's labels follow the acute naming. |

**Use it when**

- One injured hindpaw (formalin, capsaicin, or SNI) with uninjured controls in the same run.
- Standard LUPE box, 60 fps, equal-length 30-min sessions.
- Any treatment (morphine, DREADD, a new analgesic). Scores are projections onto fixed axes, so cohorts stay comparable.

**Not validated for**

- Injuries anywhere other than the hindpaw (cheek, forepaw, visceral, orofacial).
- Both hindpaws injured (no uninjured channel).
- Left- and right-injured mice in the same run; the injury-site swap applies to the whole run.
- A different arena, frame rate, or session length.
- Sedation or hyperlocomotion (e.g. 10 mg/kg morphine). Check PC1 before trusting PC2.

The paper validated the model on left-hindpaw injuries. The right-paw option in the app swaps the lick labels so the injured paw is handled consistently, but right-injured cohorts were not part of the published validation.

**Requirements**

- Your dataset should include an **uninjured/control** group or condition.
- The model files `model/LUPE-AMPS/panpainmodel30.mat` and `model/LUPE-AMPS/pain_scale_params.mat` must be present. The tab has a collapsible **"LUPE-AMPS model paths"** panel that shows whether each file was found.

**How to run**

> 1. Finish preprocessing (Steps 1 to 3) for your project.
> 2. In the **Analysis Pipeline** tab, run **Behavior CSV Classification**. LUPE-AMPS reads the per-frame CSVs it produces.
> 3. Open the **LUPE-AMPS** tab.
> 4. Under **Select Model Option**, keep **"Use original LUPE-AMPS model for novel analysis"**. (The *Create new LUPE-AMPS model on novel data* option is currently under construction.)
> 5. Under **Select Groups and Conditions**, choose what to include. These come from the sidebar, same as the Analysis Pipeline.
> 6. Under **Injury Site**, choose which hindpaw was injured (**Left** or **Right**). If the injury was on the right, the app swaps the left/right lick labels so the injured paw is always treated as the injured channel.
> 7. *Optional:* toggle **"Would you like to compare specific timepoints within your dataset?"** to also compute AMPS, state statistics, behavior statistics, and transitions inside time windows. You can define 1 to 12 windows in minutes. The app infers your recording length from the first behavior CSV (assuming 60 fps) and clips windows to it. Contiguous windows like `0-10, 10-20, 20-30` are recommended.
> 8. Click **Run LUPE-AMPS Analysis**. The button stays disabled until at least one group and one condition are selected and all time windows are valid.

**Outputs** are written to `LUPEAPP_processed_dataset/<project>/figures/behaviors_LUPE-AMPS/`, organized by pipeline section:

| Folder | Contents |
| --- | --- |
| `Section2_BehaviorStats/` | Behavior-level statistics (fraction time, bouts, durations) per group/condition |
| `Section3_BehaviorViz/` | Behavior-level figures |
| `Section6_StateModel/` | Model fit validation, individual state fractions, state-to-state transitions, behavior transitions per state |
| `Section7_StateStats/` | Latent-state fraction time, bout number, and bout duration tables |
| `Section8_StateViz/` | State occupancy and state bout line plots per group |
| `Section9_AMPS/` | The AMPS pain index per animal and per condition |
| `Timepoint_Comparison/` | Only if the timepoint toggle is on: `State_Viz`, `AMPS_Viz`, and `Behavior_Viz` recomputed within each window |

All figures are saved as SVG + PNG alongside their CSVs.

<!-- TODO: add screenshots of the LUPE-AMPS tab (model option, injury site, timepoint toggle) and an example output figure -->

LUPE-AMPS was developed by Sophie Rogers; this app version was adapted by Justin James.

---

### 🔄 Reloading a Project You Already Processed

You no longer need to retype anything. If a project folder exists in `LUPEAPP_processed_dataset/`, the app finds it.

> 1. Open the **Preprocessing Workflow** tab.
> 2. In the **"Select an existing project or create a new one"** dropdown, choose your project.
> 3. The app reads `project_info_<project>.txt` and **auto-fills the groups and conditions in the sidebar**, then shows *"All preprocessing steps are complete! 🚀"* (or the next pending step if preprocessing was interrupted).
> 4. Go to the **Analysis Pipeline** or **LUPE-AMPS** tab and run what you need. Your groups and conditions will already be in the selectors.

💡 If the sidebar does not update after choosing a project, wait for the page to finish reloading (the app triggers a refresh when it loads the metadata) or re-select the project once more.

**Walkthrough Snapshot - Reloading a Project in Preprocessing Workflow**

![Reloading Project - Step 1](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/S1a%20Reloading%20Project.png)

**Walkthrough Snapshot - Reloading a Project in Analysis Pipeline**

![Reloading Project - Step 2](https://github.com/justin05423/LUPE-2.0-App/raw/main/demo_app/S1b%20Reloading%20Project.png)

---

### 📂 Where Your Files Live

Everything the app produces goes inside your local `LUPE-2.0-App` folder:

```
LUPE-2.0-App/
└── LUPEAPP_processed_dataset/
    └── <project>/
        ├── project_info_<project>.txt        groups, conditions, file placement
        ├── raw_data_<project>.pkl            Step 1 output
        ├── binned_features_<project>.pkl     Step 2 output
        ├── behaviors_<project>.pkl           Step 3 output
        └── figures/
            ├── behaviors_csv_raw-classification/   per-frame and per-second CSVs
            ├── behavior_timepoint_comparison/
            ├── behavior_instance-durations/
            ├── behavior_individual-mouse_screening/
            ├── behaviors_LUPE-AMPS/
            └── ...one folder per analysis you ran, each with SVG, PNG, CSV, and per_mouse/
```

The `.pkl` files are what the Analysis Pipeline reads. Back up the whole `<project>/` folder if you want to move a project to another machine.

---

### 💡 Pro Tips and Troubleshooting

- **"No model file found"** in the sidebar: the classifier is missing. Download it from the README and place `model.pkl` in `model/`.
- **"Please select or create a project in the Preprocessing Workflow tab first"** on the Analysis or LUPE-AMPS tab: go back to Preprocessing Workflow and pick your project from the dropdown.
- **Timepoint Comparison, Binned Mouse Screening, or LUPE-AMPS errors out** about missing files: run **Behavior CSV Classification** first.
- **Groups or conditions missing from the Analysis selectors**: add them in the sidebar. The selectors only show what the sidebar knows about.
- **Names with spaces** (project, group, or condition) can break file paths. Use underscores.
- **Recordings are assumed to be 60 fps.** If your videos were recorded at a different rate, per-minute, per-second, and pixels/frame metrics will be off.
- **Another Streamlit app is running**: LUPE may open on a different port. Check the terminal output for the local URL.
- **Keep the app up to date** with `git fetch origin --prune` and `git reset --hard origin/main` in the `LUPE-2.0-App` folder (see [Updating LUPE App](https://github.com/justin05423/LUPE-2.0-App/tree/main?tab=readme-ov-file#updating-lupe-app)).
- **Questions or bugs?** Open an [issue](https://github.com/justin05423/LUPE-2.0-App/issues) on the repository.
