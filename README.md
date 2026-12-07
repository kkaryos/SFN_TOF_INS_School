An illustration of the instrument here : https://fantastic.karyos.eu/

https://mac-pro.tailcbe442.ts.net:10000/

# Usefull links
## McStas component manual:
https://mcstas.org/download/components/current/mcdoc.html

## McStasScript
https://panosc-vinyl.github.io/McStasScript/tutorial/McStasScript_tutorial_1_the_basics.html

# Getting started on VISA Jupyter

Follow these steps to use the **SFN TOF INS School** notebooks on VISA.

## 1. Open a terminal

In JupyterLab, open a **Terminal** from the Launcher.

## 2. Download the exercises

```bash
git clone https://github.com/kkaryos/SFN_TOF_INS_School.git
cd SFN_TOF_INS_School
```


## 3. Install everything

```bash
bash setup_sfn_school_visa_v2.sh
```

This installs the required software and adds the **Python (mcstas)** Jupyter kernel.

## 4. Reload the browser window 
To restart your instance

## 5. Start the exercises

In the JupyterLab file browser, open `SFN_TOF_INS_School` and double-click:
Start filling in the exercises in **./fill_in**

Select **Python (mcstas)** in the notebook's kernel menu (top right). Run cells with **Shift + Enter**.

**depending of the number of cores of your VISA instance change mpi=CORES , when running the simulations 
