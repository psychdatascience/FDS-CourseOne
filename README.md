# Foundations of Psychological Data Science I

The first course in data science for psychology and brain-science students (**FDS-I**). **No previous coding experience is required.** You learn to work with data in Python, step by step: Jupyter notebooks, GitHub and the terminal, Python basics, NumPy, plotting, and data wrangling with pandas.

**Instructors:** Lawrence Cormack <cormack@utexas.edu> | Franco Pestilli <pestilli@utexas.edu>

**Part of a two-course series:** this course → [Foundations of Psychological Data Science II](https://github.com/psychdatascience/FDS-CourseTwo), which continues with simulation, regression, machine learning, databases, AI and neural networks.

![YOURLIFE_1](https://user-images.githubusercontent.com/2119795/148850045-ebc1c54e-bf78-4f36-a0fd-adbb0e42fb7b.png)

## What you will be able to do

- work like a data scientist: Jupyter notebooks, the terminal, Git and GitHub;
- write Python: variables, data types, loops, conditions, functions and modules;
- read and write data files;
- compute with NumPy arrays and simulate data;
- make figures with matplotlib and seaborn;
- load, clean, reshape and combine data with pandas, including dates and time series.

## Course map

```mermaid
flowchart LR
    A[Getting set up<br/>Jupyter, GitHub,<br/>terminal, Git<br/>Tutorials 1-5] --> B[Python basics<br/>reading data, variables,<br/>containers, loops, if-logic<br/>Tutorials 6-10]
    B --> C[NumPy, plotting<br/>and functions<br/>Tutorials 11-14]
    C --> D[Working with data<br/>pandas, wrangling,<br/>time series, seaborn<br/>Tutorials 15-22]
    D --> E[FDS II<br/>simulation, regression,<br/>machine learning, AI,<br/>neural networks]
```

---

## Getting started

### Option 1: in your browser, nothing to install

Click an **Open in Colab** badge in the tables below: the notebook opens in Google Colab and runs on Google's computers (a Google account is needed). Tutorials that read files from [`tutorials/datasets/`](tutorials/datasets) need a copy of the repository; in the first cell of the Colab notebook run:

```python
!git clone https://github.com/psychdatascience/FDS-CourseOne.git
%cd FDS-CourseOne/tutorials
```

### Option 2: on your own computer (recommended for the course)

1. **Install Python** with [Anaconda](https://www.anaconda.com/download) and install [Git](https://git-scm.com/). Tutorial 1 walks you through Anaconda and Jupyter.
2. **Get the material**, by cloning (Tutorial 5 shows how) or with **Code → Download ZIP** on GitHub:
   ```bash
   git clone https://github.com/psychdatascience/FDS-CourseOne.git
   cd FDS-CourseOne
   ```
3. **Open the notebooks:**
   ```bash
   jupyter lab
   ```
   The tutorials use `numpy`, `pandas`, `matplotlib` and `seaborn`, all included in Anaconda.

### Working through a tutorial

1. **Run it from the top** (**Run → Run All Cells**, or one cell at a time with Shift-Enter): later cells use variables defined in earlier ones. A `NameError` usually means an earlier cell has not been run.
2. **Read, then change things.** Edit a number, re-run the cell and see what happens.
3. **Do the exercises** before looking anything up; the mistakes are where the learning happens.

---

## How the files are named

All tutorials are in the [`tutorials/`](tutorials) folder, together with the `datasets/` and `assets/` (images) they use. Each tutorial is named `tuNNN_Topic`: the number gives the order of the course, the name its subject. Some numbers have several parts (for example the three terminal tutorials, all number 4). Files ending in `.ipynb` are Jupyter notebooks; files ending in `.md` are written tutorials done in the browser, the terminal or on GitHub.

---

## The tutorials

### Getting set up: Jupyter, GitHub and the terminal

| # | tutorial | run online |
|---|---|---|
| 1 | [Anaconda and Jupyter notebooks](tutorials/tu001_AnacondaAndJupyter.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu001_AnacondaAndJupyter.ipynb) |
| 2 | [GitHub: overview and making an account](tutorials/tu002_GitHubOverview.md) |  |
| 3 | [Making a repository; writing Markdown](tutorials/tu003_MakeARepoAndMarkdown.md) |  |
| 4 | [The terminal and the file system](tutorials/tu004_TerminalAndFileSystem.md) |  |
| 4 | [Basic shell commands](tutorials/tu004_ShellCommands.md) |  |
| 4 | [File system exercises](tutorials/tu004_FileSystemExercises.md) |  |
| 5 | [Git and GitHub from the terminal](tutorials/tu005_GitViaTerminal.md) |  |
| 5 | [Cloning a repository to your computer](tutorials/tu005_GitClone.md) |  |
| 5 | [Basic Git exercise: add, commit, push, pull](tutorials/tu005_GitBasicsExercise.md) |  |
| 5 | [Homework: terminal, Git and GitHub](tutorials/tu005_HW_TerminalGitGitHub.md) |  |

### Python basics

| # | tutorial | run online |
|---|---|---|
| 6 | [Reading and writing data files](tutorials/tu006_ReadingWritingData.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu006_ReadingWritingData.ipynb) |
| 7 | [Variables and operators](tutorials/tu007_BasicPython.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu007_BasicPython.ipynb) |
| 8 | [Data types and containers: lists, tuples, dictionaries](tutorials/tu008_DataTypesContainers.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu008_DataTypesContainers.ipynb) |
| 9 | [Control flow I: loops](tutorials/tu009_ControlFlowLoops.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu009_ControlFlowLoops.ipynb) |
| 10 | [Control flow II: if-logic](tutorials/tu010_ControlFlowIfLogic.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu010_ControlFlowIfLogic.ipynb) |

### NumPy, plotting and functions

| # | tutorial | run online |
|---|---|---|
| 11 | [NumPy: numerical operations](tutorials/tu011_NumpyIntro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu011_NumpyIntro.ipynb) |
| 11 | [NumPy: loops and logical operators with arrays](tutorials/tu011_NumpyLoopsAndLogic.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu011_NumpyLoopsAndLogic.ipynb) |
| 12 | [Plotting with matplotlib](tutorials/tu012_MatplotlibIntro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu012_MatplotlibIntro.ipynb) |
| 12 | [Review](tutorials/tu012_Review.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu012_Review.ipynb) |
| 13 | [NumPy: understanding and creating data](tutorials/tu013_NumpyGeneratingData.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu013_NumpyGeneratingData.ipynb) |
| 14 | [Reusing code with functions](tutorials/tu014_Functions.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu014_Functions.ipynb) |

### Working with data: pandas, wrangling, time series, seaborn

| # | tutorial | run online |
|---|---|---|
| 15 | [Pandas I: fundamental objects](tutorials/tu015_PandasIntro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu015_PandasIntro.ipynb) |
| 16 | [Data wrangling: making data useful for analysis](tutorials/tu016_DataWrangling.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu016_DataWrangling.ipynb) |
| 17 | [Automating data wrangling](tutorials/tu017_DataWranglingAutomation.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu017_DataWranglingAutomation.ipynb) |
| 18 | [Pandas: indexing and advanced data manipulation](tutorials/tu018_PandasIndexingAdvanced.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu018_PandasIndexingAdvanced.ipynb) |
| 19 | [Writing your own Python modules](tutorials/tu019_PythonModules.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu019_PythonModules.ipynb) |
| 19 | [Review: loops and indexing with data frames](tutorials/tu019_ReviewIndexingAndLoops.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu019_ReviewIndexingAndLoops.ipynb) |
| 20 | [Dates and time series I](tutorials/tu020_TimeSeriesI.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu020_TimeSeriesI.ipynb) |
| 21 | [Seaborn overview](tutorials/tu021_SeabornIntro.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu021_SeabornIntro.ipynb) |
| 22 | [Dates and time series II](tutorials/tu022_TimeSeriesII.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/psychdatascience/FDS-CourseOne/blob/main/tutorials/tu022_TimeSeriesII.ipynb) |

---

## Projects

Students apply what they learn in a [data visualisation project](projects/DataVisualizationProject.md); an [example project](examples/VisualizationProject.ipynb) shows what one can look like.

---

## Course information

### Course description

This course lays the foundation for data science education targeting psychological and brain science students. No previous coding experience is required. The students will be introduced to basic concepts and tools for data analysis. The focus is on hands-on practice and enjoyable learning. The course will use python as the programming language, and Jupyter Notebooks as the development environment (our “home base”) for the examples, tutorials, and assignments. We use Jupyterlab Notebooks because they are both the industry standard and a nice way to load, visualize, and analyze data as well as describe our findings in one environment.  We will also learn GitHub to document changes and backup our work and, eventually, for use as a collaboration tool. 

The course is flipped, meaning that the students will be required to follow short pre-recorded video lectures and or written tutorials, and then we’ll spend the class time actually writing code and playing with data. Hands-on data analysis, final projects and associated presentations will be mandatory for the completion of the course. The final outcome for the class is that each student will have a GitHub repository with all of their work (Jupyter notebooks, data, etc.), including a final project that will be presented to the class. 

Specific topics to be covered include: GitHub, Jupyter Notebooks, Python Programming, Data Visualization, Simulation and Data analysis, Data Modelling, Ordinary Least-square regression and Generalized Linear Models. 

Course Prerequisites There are no prerequisites for the course.

### Requirements

- BYOL - Bring Your Own Laptop to class for hands on participation. The College or Department might have a loaner service for the duration of the course.

- Software installed on your laptop:

 - Python installation via Anaconda: https://www.anaconda.com/products/individual.
 - The git code management tool: https://git-scm.com/.

- Read Understand and Respect the class code of conduct (see below under POLICIES)
- Remember this class is about learning and having fun. We are here to provide you with the opportunity to learn something helpful for your future.

### Learning activities

This class will comprise various learning activities. 
A. In-class coding exercises to walk through the coding and data analysis tools. 

B. Papers, book chapters, videos, and notes will be required as reading in preparation for some classes. 

C. Project-driven data analysis students will complete a series of reports to practice the coding and data concepts covered by the tutorials.

---

## Also in this repository

| file or folder | contents |
|---|---|
| [`TutorialsList.md`](TutorialsList.md) | the list of tutorials |
| [`cheatsheets/`](cheatsheets) | Git and GitHub reference sheets and handouts |
| [`projects/`](projects) | the [data visualisation project](projects/DataVisualizationProject.md) |
| [`examples/`](examples) | example notebooks: a plotting-function exercise, an exercise for Tutorial 21, an example visualisation project, and [a short history of Monte Carlo simulation](examples/MonteCarloHistory.ipynb) |
| [`course-notes/`](course-notes) | the [outline of the first class](course-notes/IntroDayOne.md) |
| [`REFERENCES.md`](REFERENCES.md) | sources of the examples, data and code used in the course |
| [`unused/`](unused) | earlier versions of tutorials, kept for reference |

## Found a mistake?

Open an [issue](https://github.com/psychdatascience/FDS-CourseOne/issues), or fix it yourself with a pull request, as practised in Tutorials 3 and 5.

## License

The course material is released under the [MIT License](LICENSE).
