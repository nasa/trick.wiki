| [Home](Home) → [Tutorial Home](Tutorial) → Trick Simulation Architecture |
|--------------------------------------------------------|

<!-- Section -->
<a id=architecture-of-a-trick-simulation></a>
## Architecture of a Trick Simulation

**Contents**

* [The Simulation Definition File](#the-simulation-definition-file)<br>
* [The Parts of an S_define](#the-parts-of-an-sdefine)<br>

***

Trick builds computer simulations by combining Trick parts with the user-defined
parts. The Trick parts add capabilities that are commonly needed in computer
simulations, so that we can concentrate on the user-defined parts, that make our
simulation unique.

At the top of our non-Trick simulation program, we defined all of our variables. These represent the state of our cannonball model. 

We divided our code into well-defined tasks : 

* Initialization of variables by assignment
* Initialization of variables by calculation.
* Periodic calculation of the model state.
* Cleanup/Shutdown.

We also made sure that our tasks were executed in the appropriate order. 
Some tasks only executed once. The task that calculates the state for each time step was executed periodically.

A Trick-based simulation would be organized in a similar way, but would provide much more capability ... **automatically**. By scanning the model code for data-type information, task scheduling requirements, and other model code details, Trick is able to generate commonly needed computer simulation capabilities with little or no user effort.

---
 
<a id=the-simulation-definition-file></a>
### The Simulation Definition File (S_define)

To build a simulation, Trick first needs to "learn" about the parts that make 
the particular simulation unique. It needs to learn about the specific variables,
data types, functions, and scheduling requirements of a simulation's models.
This starts with the simulation definition file (S\_define), an example of which
is shown below.

### Example S_define File

![](tutorial/images/S_define_pic.png)

An S_define file specifies, and ties together everything necessary to build a
simulation:

* The source code that implements the simulation models.
* The data-types for the model(s) and Trick utilities.
* The specific variable instances of the data-types.
* Job scheduling Specifications

---

<a id=the-parts-of-an-sdefine></a>
### The Parts of an S_define

At the top of the S_define file is a special comment block, containing a couple
of TRICK keywords, followed by information in parentheses. 

The ```PURPOSE:``` keyword (note that the colon is part of the keyword)
specifies a brief description of the S\_define file. It is mandatory.

```LIBRARY DEPENDENCIES``` specifies the model source files that need to be
compiled before building the simulation. Trick headers in these files
may specify additional source code dependencies, and so forth. Libraries may
also be specified for linking into the final simulation executable.

The ```default_trick_sys.sm``` file defines variables and data-types necessary 
to provide the standard features of any Trick-based simulation. Its inclusion
is mandatory. Every S\_define file should contain the following line:

```#include "sim_objects/default_trick_sys.sm"```

Header files that supply data-types for user-defined models should be
included using ```##include```. Note the double hash (#). 
 
```Trick::SimObject``` is a special base-class data-type for creating new class data-types that group 1) related data members of a model, and 2) job scheduling specifications for a model. The example above declares a new class ```CannonSimObject``` that contains one data member ```cannon```, and three job specifications. 

Once a new SimObject-derived class has been defined, we can create an instance of it.
In the example above the variable ```dyn``` is an instance of ```CannonSimObject```.
That is, it is one instance of our cannonball model. If we were to create a second instance of 
```CannonSimObject``` then our simulation would contain two independently runnable cannonball models. 

In the following sections we'll create the parts for a Trick-based cannonball simulation, and build it.

---
