Welcome to the OSPSuite.ReportingEngine wiki!

# Introduction

The core of the reporting engine is the `workflow`.  A `workflow` is composed of a series `tasks`, which are units of work that are executed in sequence.  

Two standard workflows have been implemented:
* A _mean model workflow_ that performs `tasks` on a single `pkml` "mean model" that contains data for a mean individual,     
* A _population workflow_ that performs `tasks` on a single `pkml` model for an entire population.  The parameters specific to individuals in a population are stored in a CSV data file, typically output by PKSim.

The `tasks` that can be performed in a workflow consist of three primary tasks, each of which can have secondary tasks based on the results of their respective core task.


## Mean model workflow tasks
The core tasks and sub-tasks of the mean model workflow are
* **Primary task 1:** Simulation of the mean individual model. 
  - _Secondary task a_: Create a mass balance plot for the simulated model.
  - _Secondary task b_: Create a time profile plot for outputs of the simulated model.
  - _Secondary task c_: Create an absorption plot for the simulated model.

* **Primary task 2:** Calculation of PK parameters from a mean model simulation (from Task 1)
  - _Secondary a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 3:** Sensitivity analysis of the PK parameters from a mean model simulation (from Task 1)
  - _Secondary a_: Create plots and tables based on sensitivity analysis. 

      # CORE STAGE 2:  CALCULATE PK PARAMETER
      # 2a - PK parameter Plot

      # CORE STAGE 3:  CALCULATE SENSITIVITY
      # 3a - Plots and Tables based on sensitivity results