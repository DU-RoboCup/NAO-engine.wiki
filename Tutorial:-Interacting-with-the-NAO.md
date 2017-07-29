# Tutorial: Interacting with the NAO
---
In the following tutorial, we will demonstrate how to write a module capable of directly communicating with the NAO's hardware. You will be able to both read sensor values and write hardware values to the NAO using the NAOInterface. Please make sure you review the following material before continuing:

* [The Module Development Tutorial](https://github.com/DU-RoboCup/NAO-engine/wiki/Module-Tutorial)
*  [Inter-Module Communication Tutorial](https://github.com/DU-RoboCup/NAO-engine/wiki/Inter-Module-Communication-Tutorial#adding-bazaar-support) (Especially the bit on using the Bazaar).
* [Talking to the NAO (IPC)](https://github.com/DU-RoboCup/NAO-engine/wiki/Talking-to-NAO-%28IPC%29)
* NAOInterface API (tbd)

Awesome! With those prerequisites out of the way you'll be able to jump right in and create _fantastically efficient_ and most importantly _safe_ modules that will make the NAO do things other then just sit there and complain about being bored all day or whine all day to other robots about his depression causing [Steve](https://www.indy100.com/article/steve-suicidal-robot-killed-drowned-fountain-washinton-knightscope-7851356) to off himself.

---
## Overview
The overview follows from the diagram found in the "[Talking to the NAO (IPC)](https://github.com/DU-RoboCup/NAO-engine/wiki/Talking-to-NAO-%28IPC%29)" wiki page. Without going into too much unneeded detail, the NAOInterface locks the shared memory using a semaphore when it's run. It then copies all of the data which is a c-style array of floats to a `std::vector<float>`. The exact step looks like this ([or can be viewed here](https://github.com/DU-RoboCup/NAO-engine/blob/master/src/modules/base/NAOInterface.cpp#L127)):
```c++
std::vector<float> t_sensor_values(NumOfSensorIds);
std::vector<float> t_actuator_values(NumOfActuatorIds);

...
//Ensure we can get safe access to the data
while(!sem_trywait(semaphore));
//Copy the most recent values to a local NAOEngine Copy
std::copy(&pineappleJuice->sensor_values[0], &pineappleJuice->sensor_values[NumOfSensorIds], t_sensor_values.begin());
std::copy(&pineappleJuice->actuator_values[0], &pineappleJuice->actuator_values[NumOfActuatorIds], t_actuator_values.begin());
//Notify all users of the semaphore we're done.
sem_post(semaphore);
...
```

After this code gets executed, we will have a copy of both the most recent Sensor Values and Actuator Values for the NAO. The timing of this update is 10ms from the NAO + how long it takes for the NAOInterface Module to be run again. It's essentially soft real-time. If you look at the Code in NAOInterface, you'll see we put pointers to these two vectors into the Bazaar with the **key** values:

1. `sensor_data`
2. `actuator_data`

However, due to objects being stored in the Bazaar as the type `boost::any` great flexibility is allowed for the data that can be stored at the cost of some headaches with converting the data in the Bazaar to usable types. The biggest advantage to this is one global map containing data shared between modules (**note: Modules must be assigned the same thread, the bazaar is not thread safe. The thread of a module is configured in the `config.module` file)**. We'll cover more on accessing and modifying data from the Bazaar in the latter section labeled "Working with the Bazaar".

---
## Creating Your Module For Basic Interaction
Ok, here comes the fun part. Due note a lot of this bit is similar to the boilerplate code seen in other tutorials. I will not include Cmake integration info since that can be found in [the Module Development Tutorial](https://github.com/DU-RoboCup/NAO-engine/wiki/Module-Tutorial).

### Part 1. Initial Module Setup
```cpp
//hello_nao_module.cpp
//Source File Part 1

#include "include/modules/motion/hello_nao_module.h"

// ================== BEGIN REQUIRED MODULE FUNCTION  ================== //
REGISTER_MODULE(HelloNao);

HelloNao *HelloNao::instance;
HelloNao *HelloNao::Instance()
{
    if(UNLIKELY(HelloNao::instance == 0))
    {
        HelloNao::instance = new HelloNao();
    }
    return HelloNao::instance;
}

bool HelloNao::RunFrame()
{
    //gives us function call traces for debugging
    BOOST_LOG_FUNCTION();


    //All your core code should go here since this is what gets called every time the module is run.   
    return true;
}

bool HelloNao::ProcessIntent(Intent &i)
{
    pending_intents.push_back(i);
    return true;
}

bool HelloNao::Install()
{
    LOG_DEBUG << "Installed 'HelloNao' Module!";
    return true;
}

bool HelloNao::Uninstall()
{
    //Do any cleanup here. If you did any memory allocation please free it here. If you used any smart pointers (namely shared_ptr) ensure their reference count is 0 so that they may be cleaned up.
    return true;
}
// ================== END REQUIRED MODULE FUNCTION  ================== //


//Not Strictly required since we're using the singleton pattern, but I like using a constructor. Just ensure the constructor is private.
HelloNao::HelloNao()
{
	LOG_DEBUG << "The Hello Nao module has been constructed";
}
```

And of course the relevant header file:

```c++
//hello_nao_module.h

#ifndef _HELLO_NAO_H_
#define _HELLO_NAO_H_

//Common NAO-Engine includes
#include "include/common.h"
#include "include/modules/module.h"
#include "include/memory/intent.h"
#include "include/debug/debugging.h"

//Get access to hardware info
#include "include/util/hardwaremap.h"

class HelloNao: public Module
{

public:
    //Required Module Functions
    static HelloNao* Instance();
    bool RunFrame();
    bool ProcessIntent(Intent &i);
    bool Install();
    bool Uninstall();
private:
    HelloNao();
    static HelloNao *instance;
    PendingIntents pending_intents;
};
#endif /*HelloNao*/
```

And that concludes our initial setup for our module. It should compile and run perfectly well in the NAOEngine in this current state. As a suggestion for moving forward, I highly check that it actually does build and run in NAOInterface before moving forward. 

---
### Part 2. Communicating with the NAO's hardware

Okay, here's where things get interesting. We're going to do something crazy for efficiency that will result in catastrophic and undefinable results if the NAOInterface and your module run in different threads. What were going to do now is directly modify those two vectors of data `std::vector<float> sensor_data` and `std::vector<float> actuator_data` created by another module, directly with 0-copies needing to be made, and in blazing fast constant time access using the power of the Bazaar and Pointers. If you feel like you're currently weak on your understanding of pointers in C++, get ready for some fun insane uses of them. Trust me in the end though, it's worth it for the speed!!! But first, we must learn some dark magic.

#### A brief aside on Boost.Any
If your familiar with the laxness of pythons duck typing variable assignment (i.e. if it looks like a duck and quacks like a duck, it's probably a duck), then I have a special treat for you. C++ has support for something similar, but not as friendly, as the C++ ISO committee get anxious around anything resembling a duck (ever since the incident in '99). Nonetheless, `boost::any` and the recently approved `std::any` in ISO C++17 allows for **Dynamic Typing!** How cool is that? For example:
```c++
int apples = 42;
apples = "I like apples"; //COMPILE ERROR
boost::any apples = 42;
apples = "I like apples"; //Compiles Fine!
apples = 3.14562f; //Compiles Fine!
```
We can turn anything into a `boost::any` object trivially, but converting it back is a pain since the `typeid` of a boost any object is just `any`. Here's an example of the incorrect and correct ways to use boost any.

```c++
//Incorrect way
boost::any apples = 42;
std::cout << apples << '\n'; //ERROR
apples = "Apples";
std::cout << apples << '\n'; //ERROR

//Correct Way
boost::any apples = 42;
boost::any apples2 = "So many apples!"
try
{
    int cast_apples = boost::any_cast<int>(apples);
    std::cout << cast_apples << '\n';
    std::string cast_apples_2 = boost::any_cast<std::string(apples2);
    std::cout << "I have " << cast_apples_2 << '\n';
}
```
This is just a simple example, but imagine the power of creating hashmaps with value types of boost::any! That's exactly what we do and it lets us store ANYTHING, any type of data, accessible in constant or logarithmic time! It's just a small example of the awesome power of modern C++.

#### Modifying the Module

We can now modify our module. You may ask why the `boost::any_cast<...>(...)` below are so odd, well that's because the KV pair type in the Bazaar is: `std::map<std::string, std::shared_ptr<boost::any>>`, thus we need to deference the pointer before any cast operation. 

We will now add functionality to subscribe to the Bazaar data NAOInterface has created as well as functionality to update the data. In the last part of this tutorial, we will make the NAO's head move back and forth.

Let's begin by updating our header file with all the stuff we need:
```c++
//hello_nao_module.h

#ifndef _HELLO_NAO_H_
#define _HELLO_NAO_H_

//Common NAO-Engine includes
#include "include/common.h"
#include "include/modules/module.h"
#include "include/memory/intent.h"
#include "include/debug/debugging.h"

//Get access to hardware info
#include "include/util/hardwaremap.h"

class HelloNao: public Module
{

public:
    ...
    void initialize_bazaar_access();
    bool get_hardware_data();
    bool set_hardware_data();
private:
    ...

    //Variables for the Bazaar
    uint32_t sensor_subscription_id, actuator_subscription_id;
    bool subscribe_return_code;
    std::shared_ptr<boost::any> sensor_values_dt, actuator_values_dt; //Pointers to dynamic types. 
    const float *sensor_values; //These are kept const since they are immutable values on the NAO.
    float *actuator_values;
    const std::vector<float> *sensor_vals;
    std::vector<float> *actuator_vals;
    
    //Provides an easy and safe to use function for getting hardware names.
    HardwareMap hardware_map;
};
#endif /*HelloNao*/
```
Alright, with our header file update, we can move on to the nitty-gritty work. We will modify the cpp file we created above.

```c++
//hello_nao_module.cpp
//Source File Part 2

...

bool HelloNao::RunFrame()
{
    //gives us function call traces for debugging
    BOOST_LOG_FUNCTION();
    
    return true;
}

...

HelloNao::HelloNao()
{
    ...
    //Ensures that the Bazaar access is setup before Run is called.
    initialize_bazaar_access();
    ...
}

/**
  * We initialize our access to the Bazaar here.
  * We must ensure that a connection was made so 
  * that the NAOEngine doesn't crash. A connection failure can occur in a multi-threaded scenario, or if NAOInterface is run first after HelloNao.
**/

/**
  * \brief initialize_bazaar_access: Attempts to access hardware data from the bazaar.
  *                                  Updates the variable subscribe_return_code depending on whether access succeeded.
  **/
void HelloNao::initialize_bazaar_access()
{
    sensor_subscription_id = Bazaar::Subscribe("sensor_data", this->instance, "HelloNao/NAOInterface/Notify Sensor Change");
    actuator_subscription_id = Bazaar::Subscribe("actuator_data", this->instance, "HelloNao/NAOInterface/Notify Actuator Change");

    //Verify we have subscribed by looking at the return codes:
    if(sensor_subscription_id && actuator_subscription_id)
    {
	//Get our boost::any dynamic pointers from the Bazaar. In this state, these are pretty much unusable.
        sensor_values_dt = Bazaar::Get("sensor_data");
        actuator_values_dt = Bazaar::Get("actuator_data");
        subscribe_return_code = true;
        LOG_DEBUG << "Bazaar Connections established for HelloNao!";
    }
    else
    {
        LOG_WARNING << "One of the subscription return codes was false!";
        subscribe_return_code = false;
    }
}

//Now that we (hopefully) have our initial Bazaar access setup we can begin reading and rewriting real values through NAOInterface:

/**
  * \brief get_hardware_data: Provides direct pointer access to sensor and actuator values.
  * You only need to update the actuator values.
  * as stated before, changing sensor_values with result in a compile error. This is intentional.
  **/
bool Kinematics::get_hardware_data()
{
	BOOST_LOG_FUNCTION();
	try
	{
		//Ensure our arrays were properly setup from the Bazaar initialization
		//WARNING: It gets complicated here. I'll explain afterward whats going on.
		if(subscribe_return_code)
		{
			sensor_vals = (boost::any_cast<std::vector<float>>(&*sensor_values_dt)); //immutable
			actuator_vals = (boost::any_cast<std::vector<float>>(&*actuator_values_dt)); //mutable
		}
		else
		{
			LOG_WARNING << "One or both of the bazaar values is a null pointer. This means they likely were never created or were removed.";
			return false;
		}
		return true;
	}
	catch(const boost::bad_any_cast &e)
	{
		LOG_WARNING << "A Bad Boost anycast occurred: " << e.what();
	}
	return false;

```
Cool we now have the ability to receive and interpret **ALL** of the sensor and actuator data that NAO gives Interface and NAOInterface gives us! Pretty neat! Maybe a little confusing? Ok, I'll explain the what I consider the most wtf part:
```c++
//Header file:
private:
  const std::vector<float> *sensor_vals; 
  std::vector<float> *actuator_vals;
//Source file:

...

sensor_vals = (boost::any_cast<std::vector<float>>(&*sensor_values_dt)); //immutable
			actuator_vals = (boost::any_cast<std::vector<float>>(&*actuator_values_dt)); //mutable
...

```
##### Some Closure
Ok, the reason we do this is to ensure only one copy of the already once-copied data exists in the system which can be shared between modules. Were assigning the end result to two `std::vector<float> *`, who will have direct access to the data. Now for the casting bit... Because we are getting a value of type `std::shared_ptr<boost::any>` we must deference the pointer before we cast like so:
```c++ 
auto deref_cast = boost::any_cast<std::vector<float>>(*actuator_values_dt); //ERROR
std::vector<flaot> actuator_vals = boost::any_cast<std::vector<float>>(&*actuator_values_dt); //Correct!
``` 
The problem with this is it gives us a **copy** of the data. No, we need a pointer to the original data in the bazaar, to we get the reference of the deference'd, cast data, then assign the reference of that data to a pointer of our own `std::vector<float> actuator_data`. It's a little confusing but allows for faster performance and less memory usage. **note: The reference of the referenced pointer bit only applies to STL containers. A C-Style array does not need this part (check out NAOInterface)**.

### Part 3  Testing by Making the Head Move...

---

# Advanced Data Collection
This tutorial will show you how to effectively collection data from the various cameras, microphones, IMU's, and various other advanced sensors of the NAO. (TBD)
