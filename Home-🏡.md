# Welcome to the LUPE 2.0 App wiki! 🏡

![LUPE logo](https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/public/logo.png)

**LUPE (Light Automated Pain Evaluator)** is an automated pipeline for classifying pain-related behavior in mice. High-speed infrared video is captured from below the LUPE Box, pose is estimated with a 20-body-point DeepLabCut model, and behavior is classified into six categories with A-SOiD. The LUPE 2.0 App wraps this pipeline in an interactive Streamlit interface with built-in analysis, interactive visuals, and downloadable CSVs for easy integration into your existing workflow.

![Annotated Vids](https://raw.githubusercontent.com/justin05423/LUPE-2.0-App/main/public/annotated_vids_all.gif)

---

## 📄 Associated Publication

LUPE is described and validated in our peer-reviewed publication in *Nature*:

> **Oswell CS\*, Rogers SA\*, James JG\*, McCall NM, Hsu AI, Salimando GJ, et al., Yttri EA, Corder G.**
> *Mimicking opioid analgesia in cortical pain circuits.*
> **Nature (2025).** doi: 10.1038/s41586-025-09908-w
> 🔗 https://www.nature.com/articles/s41586-025-09908-w
> \*co-first authors

If you use LUPE in your research, please cite this work.

---

## 🚀 Start Here

| I want to... | Go to |
| --- | --- |
| Install and launch the app | [Installation & App Start Guide](https://github.com/justin05423/LUPE-2.0-App#local-installation--app-start-guide) (README) |
| Update an existing install | [Updating LUPE App](https://github.com/justin05423/LUPE-2.0-App#updating-lupe-app) (README) |
| Learn how to use the app | [LUPE 2.0 App Walkthrough 🚀](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-App-Walkthrough--%F0%9F%9A%80) |
| Build the physical LUPE Box | [LUPE 2.0 Build 🛠️ 🧰](https://github.com/justin05423/LUPE-2.0-App/wiki/LUPE-2.0-Build-%F0%9F%9B%A0%EF%B8%8F-%F0%9F%A7%B0) |
| Run the pipeline in Jupyter Notebooks | [LUPE 2.0 Notebook Analysis Package](https://github.com/justin05423/LUPE-2.0-NotebookAnalysisPackage) |
| Download the pre-trained models | [A-SOiD model](https://upenn.box.com/s/9rfslrvcc7m6fji8bmgktnegghyu88b0) · [DLC model](https://upenn.box.com/s/av3i14c64rj6zls9lz6pda0it5b5q7f3) |

> 💡 The App is best for most users and requires no coding. The Notebook Analysis Package is for advanced users who want direct control over the analysis scripts.

---

## 🧠 Under the Hood

- [DeepLabCut](https://github.com/DeepLabCut) for markerless pose estimation
- [A-SOiD](https://github.com/YttriLab/A-SOID) for behavior classification
- [Streamlit](https://streamlit.io/) for the interactive interface

Both models ship pre-trained; see the [System Requirements](https://github.com/justin05423/LUPE-2.0-App#system-requirements) in the README for supported operating systems and dependencies.

---

## 🤝 Contacting

**Project Funding**
Collaboration between the [Corder Lab](https://corderlab.com/) at the University of Pennsylvania and the [Yttri Lab](https://labs.bio.cmu.edu/yttri/) at Carnegie Mellon University.

**Contributors**
Justin James [(Corder Lab)](https://corderlab.com/) actively develops and maintains this repository / cloud resource.
Other contributors include: Alexander Hsu [(Yttri Lab)](https://labs.bio.cmu.edu/yttri/).

**Questions or issues?** Open an [issue](https://github.com/justin05423/LUPE-2.0-App/issues) on the repository.

---

## License

LUPE is released under a Clear BSD License and is intended for research / academic use only.
