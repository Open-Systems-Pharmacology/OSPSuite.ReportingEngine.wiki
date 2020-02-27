Welcome to the OSPSuite.ReportingEngine wiki!

# Introduction

The core of the reporting engine is the `workflow`.  A `workflow` is composed of a series `tasks`, which are units of work that are executed in sequence on (possibly multiple) entities that are called 'simulation sets'.  

Two standard workflows have been implemented:
* A _mean model workflow_ that performs `tasks` on a 'simulation set' that consists of a `pkml` simulation, possibly combined with observed data.  
* A _population workflow_ that performs `tasks` on a 'simulation set' that consists of a `pkml` simulation and a population and, optionally, observed data.  The parameters specific to individuals in a population are stored in a CSV file data of the same format as that output by PKSim.

The `tasks` that can be performed in a workflow consist of three primary tasks, each of which can have secondary tasks based on the results of their respective core task.

A 'simulation set' is an R6 class object that consists of a model, optionally combined with a population and with observed data.  

### Mean model workflow tasks
The mean model workflow operates on a The tasks of the mean model workflow are
* **Primary task 1:** Simulation of the mean model. The output of this stage is a CSV file containing the model's simulated outputs over the simulation time of the experiment.
  - _Secondary task a_: Create a mass balance plot for the simulated model.
  - _Secondary task b_: Create a time profile plot for outputs of the simulated model.
  - _Secondary task c_: Create an absorption plot for the simulated model.

* **Primary task 2:** Calculation of PK parameters from a mean model simulation (from Task 1).  The output of this stage is a CSV file containing the PK parameter evaluated for each simulated output of the model.
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 3:** Sensitivity analysis of the PK parameters of a mean model.  The output of this stage is a CSV file containing the sensitivities of each PK parameter to user-specified model parameters.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 


### Population workflow tasks
The tasks of the population workflow are

* **Primary task 0:** Create a mass balance plot for the simulated model.

* **Primary task 1:** Simulation of the model for a population.  The output of this stage is a CSV file that contain's the simulated outputs of the model, over time, for each individual in the population.
  - _Secondary task a_: Create a mass balance plot for the simulated model.
  - _Secondary task b_: Create a time profile plot for outputs of the simulated model.
  - _Secondary task c_: Create an absorption plot for the simulated model.

* **Primary task 2:** Calculation of PK parameters from a mean model simulation (from Task 1).
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 3:** Sensitivity analysis of the PK parameters of a mean model.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 