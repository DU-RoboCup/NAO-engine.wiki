# Contexts

The context is the main "session" that runs on the robot. Started by the watchdog class, and passed a number of threads, the context is responsible for managing the multiple threads, each thread level schedule, and the loaded modules. 

### Module Loading

Contexts share a single module loader across all contexts, which means that a module may be in use by multiple contexts (though unless running on a distributed system, no more than one context should be required). Each context loads initial modules based on it's own .config file (passed during the creation of the context). 

### Threading

The current version of the context is built to support NUM_THREADS (defined to 2), with each thread having it's own schedule. This means that the thread number that a particular module is designed to run on is specified in the `.module` file. 

### Configuration

The one context that we start in our code uses the 'config/main.config' file, which contains the following fields:
`len_init_modules`: The number of modules to initialize when the context starts (must match the length of the init_modules[] below.
`init_modules[]`: The .module names. Note that the context searches for .module files only in the modules folder of the config file. 