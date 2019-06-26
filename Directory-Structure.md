This page describes the organization of folders (and sub-folders) and what should be in the folders. The links in this section should mirror the structure of the source code. The top-level folders are briefly described on this page. A more detailed description of each folder and its sub-folders may be found on the folder wiki page (linked in the heading).

### [Units](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/Units)
Units are the smallest element of Simulink code that performs any sort of operation on a signal.

### [Compositions](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/Compositions)
Compositions manage the arrangement and interconnection of units, but they do not perform any math or logic. Compositions may manage the arrangement and interconnection of other compositions.

### [Functions](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/Functions)
This folder contains stand-alone functions that are not methods within a specific class.

### [Scripts](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/Scripts)
This folder contains scripts that support various modeling and simulation tasks. For example, a script may populate the workspace with variables necessary for a simulation.

### [Sim Parameters](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/SimParameters)
This folder contains simulation parameters.

### [Test Scripts](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/TestScripts)
This folder contains test scripts.

### [Vehicle Design](https://github.com/NCSUCORE/DoEOceanKiteProject/wiki/Vehicle-Design-Folder-Information)
This folder contains aerodynamic coefficient calculations done using AVL.