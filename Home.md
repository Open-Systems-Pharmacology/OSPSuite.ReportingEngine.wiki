Welcome to the OSPSuite.ReportingEngine wiki!

# Introduction

The core of the reporting engine is the `workflow`.  A `workflow` is composed of a series `tasks`, which are units of work that are executed in sequence.  

Two standard workflows have been implemented:
* A _mean model workflow_ that performs `tasks` on a single `pkml` "mean model" that contains data for a mean individual,     
* A _population workflow_ that performs `tasks` on a single `pkml` model for an entire population.  The parameters specific to individuals in a population are stored in a CSV data file, typically output by PKSim.

The `tasks` that can be performed in a workflow consist of three core tasks, each of which can have subtasks.

The core tasks and subtasks of the mean model workflow are
* Simulation of the mean individual model  