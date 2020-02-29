Welcome to the OSPSuite.ReportingEngine wiki!

# Introduction

The core of the reporting engine is the _workflow_.  A _workflow_ is composed of a series of _tasks_, which are units of work that are executed in sequence on (possibly multiple) entities that are called _simulation sets_.  

Two standard workflows have been implemented:
* A _mean model workflow_ that performs _tasks_ on a _simulation set_ that consists of a _pkml simulation_, possibly combined with _observed data_.  
* A _population workflow_ that performs _tasks_ on a _simulation set_ that consists of a _pkml simulation_ and a _population_ and, optionally, _observed data_.  The parameters specific to individuals in a population are stored in a CSV file that is in PKSim's population data file format.

The _tasks_ that can be performed in a workflow consist of primary tasks.  Each primary task is associated with smaller secondary tasks that are based on the results of their respective primary task.

### Mean model workflow tasks
The tasks of the mean model workflow are
* **Primary task 1:** Simulation of the mean model. The output of this stage is a CSV file containing the model's simulated outputs over the simulation time of the experiment.
  - _Secondary task a_: Create a time profile plot of outputs of the simulated model.
  - _Secondary task b_: Create an absorption plot for the simulated model.

* **Primary task 2:** Calculation of mass balance. The output of this stage is a CSV file containing the simulation over time of all amounts of all molecules over the simulation time of the experiment.
  - _Secondary task a_: Create a mass balance plot for the simulated model.

* **Primary task 3:** Calculation of PK parameters from a mean model simulation (from Task 1).  The output of this stage is a CSV file containing the PK parameter evaluated for each simulated output of the model.
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 4:** Sensitivity analysis of the PK parameters of a mean model.  The output of this stage is a CSV file containing the sensitivities of each PK parameter to user-specified model parameters.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 


### Population workflow tasks
The tasks of the population workflow operate on simulation sets that contain at least a pkml model and a population data CSV file.  The tasks are as follows:
* **Primary task 1:** Create demography plots/tables for the population.

* **Primary task 2:** Simulation of the model for a population.  The output of this stage is a CSV file that contains the simulated outputs of the model, over time, for each individual in the population.
  - _Secondary task a_: Create a time profile plot of the outputs of the simulated model for the entire population. 

* **Primary task 3:** Calculation of PK parameters for each simulated model output for each individual in a population.  A CSV file stores the results of the output of this stage.
  - _Secondary task a_: Create plots and tables based on calculated PK parameters. 

* **Primary task 4:** Sensitivity analysis of the PK parameters of a population.  For each PK parameter and simulation output, the reporting engine will select the individuals from the population that yield PK parameters that lie closest to the 5%. 50% and 95% quantiles (or other user-set quantiles).  A sensitivity analysis will then be conducted on each of the selected individuals.  The sensitivity analysis results for each individual are stored in a separate CSV file.
  - _Secondary task a_: Create plots and tables based on sensitivity analysis. 


# Getting started
## Mean model workflow example
In this example, we first create a _simulation set_.  This _simulation set_ is then used to create a _mean model workflow_.  We then modify the workflow to specify what parameters we wish to vary in the sensitivity analysis.  Finally, we run the workflow.

To create the _simulation set_, we first create a path to the pkml simulation file.  A PKsim whole-body model pkml simulation, `individualPksimSim.pkml`, is available in the `ospsuite.reportingengine` `./data` directory.  In `R`, a path to this file is first created:

`simFilePath1 <- "[PATH TO FILE]/individualPksimSim.pkml"`

We next create a mean model simulation set object and name it "SET1", as follows:

`meanModelSimulationSet1<- MeanModelSet$new(simulationFile = simFilePath1, simulationSetName = "SET1")`

Next, a mean model workflow is initialized:

`meanModelWorkflow1 <- MeanModelWorkflow$new(simulationSets = list(meanModelSimulationSet1))`

The mean model workflow now has active _tasks_ that are ready to be run.  These are R6 classes and include a model simulation task, a PK parameter calculation task, and a sensitivity analysis task.  These tasks can be accessed like so:

`meanModelWorkflow1$meanModelSimulation`

`meanModelWorkflow1$meanModelPKParameters`

`meanModelWorkflow1$meanModelSensitivityAnalysis`

These tasks can be modified, activated or inactivated from their properties and methods.  For example, in order to only vary two parameter paths (`"Organism|Hematocrit"` and `"Organism|Pancreas|Volume"`) in the sensitivity analysis, we modify the sensitivity analysis task:

`meanModelWorkflow1 $meanModelSensitivityAnalysis$variableParameterPaths <- c("Organism|Hematocrit", "Organism|Pancreas|Volume")`

Finally, we run the workflow as follows:

`meanModelWorkflow1$runWorkflow()`

This creates a folder in the working directory entitled `Workflow_[DATE]_[TIME]`, where the results of the workflow are found.

## Population workflow example
As with the mean model workflow, we create a path to the model file:

`simFilePath1 <- "[PATH TO FILE]/individualPksimSim.pkml"`

Since this is a population workflow example, we also need to create a path to the population file.  The population file `popData.csv`, is available in the `ospsuite.reportingengine` `./data` directory:
 
`popFilePath <- "[PATH TO FILE]/popData.csv"`
 
Next, we create a _simulation set_: 

`populationSimulationSet <- PopModelSet$new(simulationFile = simFilePath1, populationFile = popFilePath)`

Next, a _population workflow_ is created:

`popWorkflow1 <- PopulationWorkflow$new(simulationSets = list(populationSimulationSet ))`

The tasks of the _population workflow_ can now be accessed from:

`popWorkflow1$populationSimulation`

`popWorkflow1$populationPKParameters`

`popWorkflow1$populationSensitivityAnalysis`

To limit the parameters to be varied in the sensitivity analysis to `"Organism|Hematocrit"` and `"Organism|Pancreas|Volume"`, we modify the sensitivity analysis task using 

`popWorkflow1$populationSensitivityAnalysis$variableParameterPaths <-  c("Organism|Hematocrit","Organism|Pancreas|Volume")`

Finally, the workflow is run using 

`popWorkflow1$runWorkflow()`

Once the run is complete, the results of the workflow will be saved in the folder `Workflow_[DATE]_[TIME]` in the working directory.