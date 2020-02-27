Welcome to the OSPSuite.ReportingEngine wiki!

# Introduction

The core of the reporting engine is the _workflow_.  A _workflow_ is composed of a series of _tasks_, which are units of work that are executed in sequence on (possibly multiple) entities that are called _simulation sets_.  

Two standard workflows have been implemented:
* A _mean model workflow_ that performs _tasks_ on a _simulation set_ that consists of a _pkml_ simulation, possibly combined with observed data.  
* A _population workflow_ that performs _tasks_ on a _simulation set_ that consists of a _pkml_ simulation and a population and, optionally, observed data.  The parameters specific to individuals in a population are stored in a CSV file that is in PKSim's population data file format.

The _tasks_ that can be performed in a workflow consist of three primary tasks.  Each primary task is associate with smaller secondary tasks that are based on the results of their respective primary task.

### Mean model workflow tasks
The tasks of the mean model workflow are
* **Primary task 1:** Simulation of the mean model. The output of this stage is a CSV file containing the model's simulated outputs over the simulation time of the experiment.
  - _Secondary task a_: Create a mass balance plot for the simulated model.
  - _Secondary task b_: Create a time profile plot of outputs of the simulated model.
  - _Secondary task c_: Create an absorption plot for the simulated model.

* **Primary task 2:** Calculation of PK parameters from a mean model simulation (from Task 1).  The output of this stage is a CSV file containing the PK parameter evaluated for each simulated output of the model.
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 3:** Sensitivity analysis of the PK parameters of a mean model.  The output of this stage is a CSV file containing the sensitivities of each PK parameter to user-specified model parameters.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 


### Population workflow tasks
The tasks of the population workflow operate on simulation sets that contain at least a pkml model and a population data CSV file.  The tasks are as follows:
* **Primary task 0:** Create demography plots/tables for the population.

* **Primary task 1:** Simulation of the model for a population.  The output of this stage is a CSV file that contains the simulated outputs of the model, over time, for each individual in the population.
  - _Secondary task a_: Create a time profile plot of the outputs of the simulated model for the entire population. 

* **Primary task 2:** Calculation of PK parameters for each simulated model output for each individual in a population.  A CSV file stores the results of the output of this stage.
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 3:** Sensitivity analysis of the PK parameters of a population.  For each PK parameter and simulation output, the reporting engine will select the individuals from the population that yield PK parameters that lie closest to the 5%. 50% and 95% quantiles (or other user-set quantiles).  A sensitivity analysis will then be conducted on each of the selected individuals.  The sensitivity analysis results for each individual are stored in a separate CSV file.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 


# Getting started
## Mean model example
The starting point for the mean model workflow is the _simulation set_.  This requires the path to a pkml simulation file.  Observed data can also be added to the simulation set, though this is optional.  
Two pkml model simulations are available in the `ospsuite.reportingengine` `./data` directory.  In `R`, paths to these files are first created:

 `simFilePath1 <- "[PATH TO FILE]/individualPksimSim.pkml"`

 `simFilePath2 <- "[PATH TO FILE]/simpleMobiEventSim.pkml"`

For each of these files, we next create a model set, as follows:

mm1 <- MeanModelSet$new(simulationFile = simFilePath1,simulationSetName = "SET1")
mm2 <- MeanModelSet$new(simulationFile = simFilePath2,simulationSetName = "SET2")
mmwf <- MeanModelWorkflow$new(simulationSets = list(mm1, mm2))
mmwf$runWorkflow()


