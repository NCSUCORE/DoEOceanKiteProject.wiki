This wiki page describes how to run the software.  
_This page is currently under construction._
At the time of writing, this software was written using Matlab R2018b.

# Cloning this repository

***
1. Open MATLAB.
2. Set your working directory to the location where you would like to create a folder containing the clone of this repository.
3. Right click in the current folder window and select Source Control > Manage Files.
4. Change Source control integration to Git
5. Under repository path, enter https://github.com/NCSUCORE/DoEOceanKiteProject.git
6. Under Sandbox, add the name of folder where you would like to create your local clone of this repository, eg C:\Users\yournamehere\Desktop\DoEOceanKiteProject
7. Click retrieve
8. When prompted if you would like to create the sandbox folder, select yes.

This should create a folder containing the files from the repository and change your working directory to that folder.

# Opening the software
1. Open the [Simulink Project](https://www.mathworks.com/products/simulink/projects.html) file OCTProject.prj by double clicking it in the current folder window.
2. Once the project finishes opening, select Continue.

# Explanation of basic model structure
One goal of this project is to maintain one main model that is used by all users.  Hopefully, this will prevent project sprawl.  This main model is saved at the highest level of the directory structure.  It is called "OCTModel.slx".


