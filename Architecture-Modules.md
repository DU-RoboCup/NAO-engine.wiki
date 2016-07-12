# Modules

Modules make up the base of the entire system, with each module responsible for performing operations on the robot. Each module should be designed to perform a specific task, whether it is updating a key-value pair in the system memory, or computing motion parameters for execution. When designing modules, one should always keep in mind the flexibility of the system - that is, modules should be designed to be swappable, and modules should never have dependencies that are not compiled into each module. In our build system, modules are compiled independently from the main library and only include headers from the main library, which means that they can be dynamically loaded at runtime from .so files. This allows a large amount of extensibility to the code. If you would like to change any module, it is possible to do so without re-compiling the entire code base, which means that modules can easily be swapped and tested on the robot (even during runtime using our debugging tools), which makes for simple, quick and painless debugging.

### Understanding the module structure

Modules provide an interface that can be dynamically linked to. There are a few different methods:

`Install():`The install method is called once when the module is installed to the system. When using multiple contexts, Install() is called only once for the first context. 

`Uninstall():` The Uninstall method is the same as the install method, only called when the module is unloaded. If the module is not unloaded, Uninstall is called when the program terminates by the watchdog process.

`RunFrame():` The main meat of the module structure. Every time that a module is scheduled, the RunFrame() method is called.

`ProcessIntent(Intent i):` Intents are the only way that modules can communicate with each other, and with the system in general. Because of the dynamic structure of the module, it is impossible to set up inter-module calls without introducing unwanted dependencies. Intents are string based requests that each module is responsible for parsing - they have the option to ignore any intent, or to store it for processing later in a RunFrame() call. **NO MODULE SHOULD EVER COMPUTE AN INTENT IN THIS FUNCTION** That is, this method should be used only for deciding whether or not to store an intent, and to parse it into a module readable format. ALL COMPUTATION SHOULD BE DONE IN THE RUNFRAME() CALL. 

### Writing your own module

The test-module is a good example of the main two files that should be compiled, the header file (which is necessary for the code to understand your module, and the c++ file which contains your base module source code. The header file should look like this: 

```c++
#ifndef testmoduleone
#define testmoduleone

#include <iostream>
#include "include/common.h"
#include "include/modules/module.h"
#include "include/memory/intent.h"
#include "include/debug/debugging.h"

class TestModuleOne : public Module {
	public:
		static TestModuleOne* Instance();
		void Reconfigure(std::string config_file, uint16_t id);	
		bool RunFrame();
		bool ProcessIntent(Intent &i);
		bool Install();
		bool Uninstall();
	private:
		static TestModuleOne* instance;
};
#endif
```

Notice that each module is a singleton class. The only function that was not discussed above, was the reconfigure function. Traditionally, this does not change from module to module, as it is responsible for configuring things such as the module name, FPS, loaded ID or other main configuration values, however it may be necessary in the future to add such a field. Here is where we configure base module settings based on the .module configuration file. 

We can see the actual implementation file here:

```c++

#include "include/modules/test/testmoduleone.h"



// Important module info for dynamic loading
extern "C"{Module* mkrfn() {return TestModuleOne::Instance();}}
TestModuleOne* TestModuleOne::instance;
TestModuleOne* TestModuleOne::Instance() {if (UNLIKELY(TestModuleOne::instance == 0)){TestModuleOne::instance = new TestModuleOne();}return TestModuleOne::instance;}

// Reconfiguring
void TestModuleOne::Reconfigure(std::string config_file, uint16_t id) {
	this->ModuleID = id;

	LuaTable mconfig = LuaTable::fromFile(config_file.c_str());
	this->ModuleName = mconfig["name"].get<std::string>();
	this->ModuleFPS = (int)mconfig["rfps"].get<double>();
	this->ModulePriority = (int)mconfig["mprio"].get<double>();
	this->ModuleThread = (int)mconfig["mthr"].get<double>();
}

// For the user to implement
bool TestModuleOne::RunFrame() {
	return true;
}
bool TestModuleOne::ProcessIntent(Intent &i) {
	return true;
}
bool TestModuleOne::Install() {
	return true;
}
bool TestModuleOne::Uninstall() {
	return true;
}

```

There are three sections to this c++ class shown by the comments above. The first comment section is needed for the dynamic loading, and thus, should never be changed module to module with the exception of replacing each value with their own module class instead of "TestModuleOne". The second section is the reconfiguring, which should only be changed if a global module parameter is added. Any configuration that is module specific should be done in the install function. The third section is the meat and bones of the whole matter. These are methods that should be implemented and altered by the new module user, in order to make the module function as necessary.


### Adding the module to the build system

When adding the new module to the build system, it can be tempting to compile the entire source code as the targets. Here is an example section that could be added to the CMakeLists.txt file in the src/Modules/ folder. All modules are compiled from this folder. Notice how each is compiled as a shared library, and include only their own cpp and header files, with none of the cpp and header files from the main library included. This means that they can be dynamically linked and loaded by the system. Also notice how there are two sections. Some modules that run on the robot, may not run well on an x86 processor, and vice-versa. This forked structure allows us to define the way that modules work for each, which lets us define variables which we can use in the code to, for example, switch to a simulated environment when not using the cross-compiled support. 

```cmake
if (${IS_CROSS} STREQUAL "TRUE")
        set (CMAKE_SHARED_LINKER_FLAGS "-Wl,--no-as-needed")
        qi_create_lib(tmoduleone SHARED "test/testmoduleone.cpp" "../../include/modules/test/testmoduleone.h")
        qi_use_lib(tmoduleone luatables lua boost_system boost_log boost_log_setup boost_thread)
else()
        set (CMAKE_SHARED_LINKER_FLAGS "-Wl,--no-as-needed")
        qi_create_lib(tmoduleone SHARED "test/testmoduleone.cpp" "../../include/modules/test/testmoduleone.h")
        qi_use_lib(tmoduleone luatables lua dl pthread)
        target_link_libraries(tmoduleone boost_system boost_log_setup boost_log boost_thread dl)
    set(Boost_USE_MULTITHREADED ON)
endif()
```

### Configuration

Each module must be specified by a .module configuration file placed in the 'config/modules' folder of the main source code (using the ./build.sh command copies the config folder to the main binary directory). A sample module is below:

```lua
module = {
        name = "Test Module One",
        liblocation = "../lib/libtmoduleone.so",
        rfps = 20,
        mprio = 4,
        mthr = 1
}
return module
```

The `name` and `lib-location` fields are self-explanitory. The `rfps` field contains the requested frames per second that the module should be running, and the `mprio` field contains the requested priority. Priority ranges from [0-9] with 9 being the lowest, and 0 being time-critical. Time-critical priority functions will be scheduled at their required FPS with hard scheduling, and fatal errors will be logged if the FPS is not met. The `mthr` field is the thread of the context that the module should be running on. Threads are numbered [1-NUM_THREADS], and are 1-indexed. If the thread is unspecified, or if the thread number is not one of the valid threads, the module will be scheduled on the NUM_THREADS thread, and a warning will be logged.