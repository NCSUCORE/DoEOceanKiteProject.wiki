Units are the smallest element of Simulink code that performs any sort of operation on a signal.  The folder containing units is further divided into two sub-folders, "generic" and "application specific" units.

Generic units are Simulink library blocks which could possibly be used in many models, regardless of what type of system you are modeling.  For example, a PID controller block, or a block that calculates the volume of a cylinder could be considered generic.

Application specific blocks are blocks in Simulink libraries which will probably only be applicable for this model, or an extremely similar model.  For example, a block that calculates apparent wind, or a block that calculates the buoyant force on the nodes of a tether model.

To some extend, the division of units into generic, and application-specific groups is arbitrary.  It is certainly possible to come up with examples that could fit into either category.  Instead, this folder structure is really just meant to keep things somewhat organized so that we don't end up with a single folder containing all 1 million units. 
 Further sub-division of this units folder may be necessary in the future.

