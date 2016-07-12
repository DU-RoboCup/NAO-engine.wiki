# Module Creation Tutorial

Most people will want to add modules to extend the code. This tutorial should go over the process in a hands-on way, which will do it's best to explain the code as it is written.

### Creating the files

To begin, we need to create the files necessary for the module. In this tutorial, we will create a module that prints "Hello World" to the screen every time that its' frame is called. This module is going to be called "HelloWorld", and so, we first create two folders, both called `helloworld`, one in the folder `include/modules` and one in the folder `src/modules`. We then create the `"HelloWorldModule.h"` file in the `include/modules/hellowrold` directory, and the `"HelloWorldModule.cpp"` file in the `src/modules/helloworld` directory. These two files will form the base code for our module.

### Setting up the header file

We now want to set up the header files. Open the `"HelloWorldModule.h"` file we just created, and add the header guards. Your file should now look like:

```c++
/* HelloWorldModule header */
#ifndef HelloWorldModule
#define HelloWorldModule

#endif /*HelloWorldModule*/
```

The header guards prevent the module header file from being included more than once. We then add the base definition from the module class:

```c++
/* HelloWorldModule header */
#ifndef HelloWorldModule
#define HelloWorldModule

#include "include/common.h"

class HelloWorldModule : public Module {
	public:
		void Reconfigure(std::string config_file, uint16_t id);
		bool RunFrame();
		bool ProcessIntent(Intent &i);
		bool Install();
		bool Uninstall();
	private:
};

#endif /*HelloWorldModule*/
```

In this step, we have done two major things. The first, is add the `#include "include/common.h"` line. This includes all of the commmon headers from the main program including the defintion of Module, the interface class for our new module.