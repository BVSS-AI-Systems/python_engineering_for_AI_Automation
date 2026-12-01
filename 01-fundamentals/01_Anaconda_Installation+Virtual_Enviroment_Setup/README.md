
<div align="center">

<sub><strong>0 1 &nbsp; · &nbsp; F U N D A M E N T A L S</strong></sub>

# ⚙️ Anaconda Installation & Virtual Environment Setup

**Set up the workspace. Run the first line of Python. Understand what runs it.**

![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## Overview

Every Python engineering journey starts with a reliable setup. This module covers installing Anaconda on Windows, creating an isolated virtual environment, launching Jupyter Notebook, and running a first *Hello, World!* program.

It then goes one level deeper: how a notebook actually executes code through a **kernel**, how that kernel relates to a **conda environment**, and how to use code and Markdown cells effectively.

## Files in this module

| File | Type | What it covers |
| :--- | :--- | :--- |
| [`1.1_notes_Installation_and_Hello_world.pdf`](1.1_notes_Installation_and_Hello_world.pdf) | 📝 Notes | Step-by-step guide: installing Anaconda, creating and managing a conda environment, launching Jupyter, and writing the first program |
| [`HelloWorld+Intro_to_Jupyter_Notebook.ipynb`](HelloWorld%2BIntro_to_Jupyter_Notebook.ipynb) | 💻 Notebook | First program, how notebooks and kernels work, kernel vs. virtual environment, installing packages from a cell, checkpoints, and Markdown formatting |

**Suggested order:** read the PDF notes first to set up your machine, then open the notebook and run it cell by cell.

## What you'll learn

- What Anaconda is and why it's widely used for data science, ML, and AI
- How to install Anaconda on Windows and verify it from the command prompt
- What a virtual environment is and why isolating dependencies is good engineering practice
- How to create, activate, list, and deactivate conda environments
- How to launch Jupyter Notebook and run a first *Hello, World!* program
- How notebooks work: cell → kernel → execution → output
- The difference between a **Jupyter kernel** and a **virtual environment**
- How to check which Python interpreter a notebook is using (`sys.executable`, `sys.version`)
- Installing packages from a notebook with `!pip` and `!conda`
- What checkpoints are and how to revert to one
- Markdown cells: headings, emphasis, lists, links, blockquotes, LaTeX math, and HTML

## Quick reference

```bash
# Create an environment with a specific Python version
conda create --name helloworld python=3.10

# Activate it
conda activate helloworld

# Install packages
conda install numpy pandas matplotlib

# Install and launch Jupyter inside the environment
conda install notebook
jupyter notebook

# List all environments
conda env list

# Deactivate when done
conda deactivate
```

## Key takeaway: kernel vs. environment

| | Virtual environment (`conda`) | Jupyter kernel |
| :--- | :--- | :--- |
| **Role** | Isolates Python version and packages per project | Executes notebook code and returns results |
| **Contains Python?** | ✅ Yes | ❌ No, it points to a Python interpreter |
| **Relationship** | Provides the libraries and interpreter | Must be linked to an environment to run |

> The environment decides *what* is available; the kernel decides *where* your code runs.

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| `conda` not recognized in Command Prompt | Add Anaconda to your system `PATH` environment variable, or use **Anaconda Prompt** |
| Installation fails | Temporarily turn off Windows Security / antivirus and retry as administrator |
| Notebook shows the base Python, not your environment | Open a fresh prompt → `conda activate helloworld` → `conda install notebook` → `jupyter notebook`, then re-run `sys.executable` |

## Resources

- [Anaconda Download](https://www.anaconda.com/download)
- [Anaconda Documentation](https://docs.anaconda.com/)
- [Managing conda environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
- [Jupyter Notebook Documentation](https://jupyter-notebook.readthedocs.io/)

---

<div align="center">

<sub>[⬅ Back to main README](../../README.md) · BVSS AI Systems</sub>

</div>
