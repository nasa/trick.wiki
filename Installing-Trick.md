This section discusses the Trick system hardware and software requirements and preparations necessary for a Trick installation.

It also goes into a step-by-step explanation of how to install Trick.

### 3.1 Trick System Hardware and Software Requirements

Trick runs on PCs running Linux and Macs running OSX. In general any System V/POSIX compatible UNIX workstation should accept the Trick software with very little source code porting.

### 3.2 Disk Space and Run-Time Memory Requirements

The current Trick Release with the "Ball" tutorial requires approximately 350 MB. External simulation packages may require several gigabytes. When users are developing simulations, their additional disk requirements will vary based on the size of the simulation.

Simulation run-time memory or Random Access Memory (RAM) requirements depend greatly on the models within the simulation. As of this writing in 2015, we recommend systems with 8Gb of RAM.

### 3.3 Prerequisite Packages

Trick makes use of some free third party utilities. All the following products are used by Trick and may installed as part of your OS distribution or can be downloaded from the internet.

Product | Version | Description
------- | ------- | -----------
gcc and g++ | 4.x | Compiler
java        | 1.6  | Java virtual machine used for Trick GUIs
make        | 3.78 | Handles all makes within Trick
openmotif   | 2.2.0 | X Window stuff
perl        | 5.6  | Used for CP, ICG, MIS and various utilities
python      | 2.6 | Used for input processor
swig        | 1.3.29 | Used for input processor interface

