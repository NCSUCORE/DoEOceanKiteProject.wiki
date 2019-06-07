This wiki page describes how to run the software.  
_This page is currently under construction._
At the time of writing, this software was written using Matlab R2018b.

# Cloning this repository
1. Open MATLAB.
2. Set your working directory to the location where you would like to create a folder containing the clone of this repository.
3. Right click in the current folder window and select Source Control > Manage Files.
4. Change Source control integration to Git
5. Under repository path, enter https://github.com/NCSUCORE/DoEOceanKiteProject.git
6. Under Sandbox, add the name of folder where you would like to create your local clone of this repository, eg C:\Users\yournamehere\Desktop\DoEOceanKiteProject
7. Click retrieve
8. When prompted if you would like to create the sandbox folder, select yes.

This should create a folder containing the files from the repository and change your working directory to that folder.  For more details on cloning a GitHub repository via Matlab see [here.](https://www.mathworks.com/help/matlab/matlab_prog/retrieve-from-git-repository.html)

# Opening the software
Open the [Simulink Project](https://www.mathworks.com/products/simulink/projects.html) file OCTProject.prj by double clicking it in the current folder window.

Often the [project path](https://www.mathworks.com/help/simulink/ug/specify-project-path.html) contains missing folders that the project cannot find.  If that occurs, the project loading screen shows an error.  However, the software will normally operate fine when that occurs so if the project loading screen does not close on its own, select Continue.

# Explanation of basic model structure
One goal of this project is to maintain one main model that is used by all users.  Hopefully, this will prevent project sprawl.  This main model is saved at the highest level of the directory structure.  It is called "OCTModel.slx".  This model contains three main elements, the controller, the plant, and the environment.

Each of these blocks in the model is implemented through [variant subsystem](https://www.mathworks.com/help/simulink/slref/variant-subsystems.html).  This allows the user to quickly and easily switch between different versions of plants, controllers, and environments programmatically. It is up to the user make sure that each of these three elements make sense in relation to each other.  For example, the user should not choose a controller that articulates control surfaces if they have selected a plant that does not model those surfaces.

Before running a model, it is necessary to initialize two items for each variant subsystem (plant, controller, and environment).  These are 
1. the nonvirtual output [bus](https://www.mathworks.com/help/simulink/ug/getting-started-with-buses.html) of the block, and
2. the variants associated with the variant subsystem.
Initialization of the variant subsystems is handled automatically by running OCTModel_init.m.  Initialization of the output busses is done on a case-by-case basis and must be done manually by the user.  It us up to the user to ensure that the correct output bus for their chosen variant is properly initialized and all signals in the bus object match the signals in Simulink.

Additionally, it is necessary for the user to create any constants used by their variants in the base workspace.

# Example step-by-step script for running the model
After opening the Simulink project, the user can run [example_ts.m](https://github.com/NCSUCORE/DoEOceanKiteProject/blob/2e86f1db8eef0b1563b9ac9d27e87d7774afc302/testScripts/example_ts.m#L1) located in ./testScripts.  This script contains comments explaining the process in a step-by-step manner.

