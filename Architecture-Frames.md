# Frames
It is important to understand the concept of a frame when writing modules for this code. Frames are, at their core, units of time, and are the basic block unit of time that each module has to run. That is, modules are run for exactly one frame, before passing control back to the scheduler. Modules are not interrupted during their frame time - not even for critical operations, which means that it is the responsibility of the programmer to make sure that their module is not hogging CPU time on the robot.


### Modules & Frames
Each module should be designed to run in a single 'frame' of execution, that is, a simple operation should be performed, and the control passed to the next module. Each module has a requested 'frames per second' which the scheduler attempts to adhere to, which allows some modules to get more running time than others. Ties and conflicts are broken using priority, which is assigned in the .module file of each module. Modules should be designed in such a way that only ONE simple operation is performed in each frame, and if an operation is longer, it should be extended over multiple frames (using a frame sequence [NOT IMPLEMENTED]). 
