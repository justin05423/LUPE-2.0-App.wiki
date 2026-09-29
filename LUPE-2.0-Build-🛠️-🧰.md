## Process to Create the LUPE Chamber 🛠️ 🧰

The **LUPE chamber** is designed for standardized video capture and behavioral analysis, using easily sourced materials and a reproducible layout. Because the pre-trained LUPE 2.0 pose model and classifier were built on recordings from this exact geometry, the build specifications below are what make results comparable within and across laboratories.

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/build/rig_recording_red_light.png" alt="LUPE rig in use under red light" width="900"/>
</p>
<p align="center"><em>Figure 1: The LUPE rig in use. Left: the rack in a reverse-light-cycle room with the door open. Right: the 850-nm IR strips lit inside the chamber, the acrylic cylinder on the glass floor (top) and the camera mount below the floor (bottom).</em></p>

---

## Contents

- [Overview](#overview)
- [Core components](#core-components)
- [Parts list and assembly files](#parts-list-and-assembly-files)
- [Camera configuration](#camera-configuration)
- [Design rationale: why nothing in the box moves](#design-rationale-why-nothing-in-the-box-moves)
- [Assembly reference images](#assembly-reference-images)

---

## Overview

- The chamber is constructed from commercially available components: a 42U mobile server rack as the frame, **80/20 T-slot aluminum extrusion**, **corner brackets**, **plastic sheeting** for the walls, an optical breadboard as the base, a glass floor plate, **infrared 850-nm LED strips** on a dimmer, and a Basler USB 3.0 camera below the floor.
- Key dimensions are fixed: the camera sits **300 mm below the glass floor** with a 6-mm lens, and the mouse is recorded in a **305-mm-diameter cylinder on a 254-mm glass floor**, giving a scale of about **30 pixels per cm** in the 768 x 770 frame. See [Design rationale](#design-rationale-why-nothing-in-the-box-moves) for why these are fixed.
- The **estimated total build time** is approximately **2.5 hours** once parts are in hand.

---

## Core components

Prices are what we paid in 2026 in the US and will drift; part numbers are the stable reference. The [Google Sheet](#parts-list-and-assembly-files) is the maintained list with quantities and every small part (brackets, fasteners, sheeting, wiring).

| Component | Vendor | Part number | Approx. cost |
| --- | --- | --- | --- |
| Basler ace acA2040-120um monochrome USB 3.0 camera | Basler | 35-923 | $1,050 |
| 6-mm C-series fixed focal length lens | Edmund Optics | 67-709 | $443 |
| Glass floor plate, 12" x 12" x 3/16" | McMaster-Carr | 8476K23 | $50 |
| Infrared 850-nm LED strip, 16.4 ft | waveformlighting.com | 7031.85 | $139 (+ $59 DC power supply) |
| Flicker-free LED dimmer | waveformlighting.com | 3081 | $79 |
| 25-mm rail, 12" long (1/4"-20), x4 | Thorlabs | XE25L12 | $19 each |
| Breadboard, 18" x 24" (1/4"-20) | Thorlabs | MB1824 | $429 |
| 42U 4-post mobile rack | StarTech | 4POSTRACK42 | $372 (+ $112 shelf) |
| Exhaust fan for the enclosure | AC Infinity | see Google Sheet | see Google Sheet |

A flicker-free dimmer matters: a standard PWM dimmer produces banding in a 60 fps recording.

---

## Parts list and assembly files

- 📄 [**LUPE Parts List**](https://upenn.box.com/v/LUPE-PartsList) (Box): the complete inventory of materials with part numbers and dimensions.
- 🖼️ **Adobe Illustrator assembly file**: construction diagrams and assembly orientation, [included in the same Box folder](https://upenn.box.com/v/LUPE-PartsList).
- 📊 [**LUPE System Parts, Google Sheet**](https://docs.google.com/spreadsheets/d/1e6HE1-WGocSa-nYGo8OfgbER8kQ06fm9/edit?usp=sharing&ouid=104794730286636258666&rtpof=true&sd=true): editable version of the parts list (description, vendor, part number, units needed, cost per unit, notes) for customization or lab-specific modifications.

---

## Camera configuration

- 📁 [**LUPE Camera Settings (files to load)**](https://upenn.box.com/v/LUPE-Camera-Settings) (Box): ready-to-use Basler pylon configuration files (60 fps, 768 x 770) for standardized acquisition.

Load the saved settings in pylon before every recording session rather than setting them by hand. If the camera is configured by frame interval rather than frame rate, note the true rate (one frame every 16 ms is 62.5 fps, not 60) and enter it as the project frame rate in the LUPE 2.0 App; see the [App Walkthrough](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-App-Walkthrough--%F0%9F%9A%80).

---

## Design rationale: why nothing in the box moves

Every element below is part of what the LUPE 2.0 pose model and classifier were trained on. Changing one does not break the software, but it changes what the model sees and therefore what the numbers mean. The [DeepLabCut Model and GUIs 🐭](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-DeepLabCut-Model-and-GUIs-%F0%9F%90%AD) page describes the model these constraints protect.

| Fixed element | Why it's fixed | What changes if it isn't |
| --- | --- | --- |
| **Dark enclosure, no experimenter in the room** | Mice are nocturnal prey; darkness removes the human as a looming threat and as a subjective scorer. | Vigilance replaces natural behavior; experimenter presence alters withdrawal behavior and slows habituation. |
| **Bottom-up view through the glass floor** | 16 of the 20 tracked points are paw digits and pads; only the ventral view shows them. | A top-down view hides the paws under the body; the DLC model was trained on the ventral view only. |
| **850-nm IR LED strips on a dimmer** | Invisible to mice; even, glare-free floor lighting keeps DLC keypoint confidence high. | Weak or uneven light drops keypoint confidence, so poses jump and behaviors are misclassified. |
| **Camera fixed 300 mm below the floor, 6-mm lens** | A fixed working distance means a fixed scale (about 30 px per cm); the classifier's features are pixel distances, angles and speeds. | Move or zoom the camera and the same mouse looks bigger or faster to the classifier; distance traveled is wrong. |
| **305-mm cylinder on a 254-mm glass floor** | One corner-free arena the model was trained on; the location heatmaps assume it. | A different arena changes exploration, and the heatmap outline no longer matches (new arena traces can be made if your assay is designed that way). |

---

## Assembly reference images

<p align="center">
  <img src="https://github.com/user-attachments/assets/819ae2bb-ef67-4d0a-a9b8-4193070edc09" alt="LUPE Chamber Layout" width="800"/>
</p>
<p align="center"><em>Figure 2: LUPE chamber layout and component arrangement.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/images/build/chamber_bench_photos.png" alt="Completed LUPE chamber" width="900"/>
</p>
<p align="center"><em>Figure 3: The completed chamber. Left: the rack with the chamber door open. Top right: IR strips mounted on the 80/20 frame above the breadboard base. Middle right: the camera mount on the breadboard, seen from above through the open floor. Bottom right: the exhaust fan in the enclosure wall.</em></p>

<p align="center">
  <img src="https://github.com/justin05423/LUPE-2.0-App/raw/main/images/image%20(2).png" alt="Schematic of Parts" width="800"/>
</p>
<p align="center"><em>Figure 4: Schematic of top-down and internal placement of parts.</em></p>

<p align="center">
  <img src="https://github.com/justin05423/LUPE-2.0-App/raw/main/images/image%20(3).png" alt="Top Down Platform View" width="800"/>
</p>
<p align="center"><em>Figure 5: Top-down view of the LUPE platform.</em></p>

<p align="center">
  <img src="https://github.com/justin05423/LUPE-2.0-App/raw/main/images/image%20(6).png" alt="Breadboard Base" width="800"/>
</p>
<p align="center"><em>Figure 6: Breadboard for the base of the LUPE chamber.</em></p>

<p align="center">
  <img src="https://github.com/justin05423/LUPE-2.0-App/raw/main/images/image%20(7).png" alt="Infrared LED Wiring" width="800"/>
</p>
<p align="center"><em>Figure 7: Infrared LED wiring and connection layout.</em></p>

---

*Last updated: September 2026 | LUPE v2.0 Build Specification*
