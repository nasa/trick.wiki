## Running The Simulation
You've done a lot of work to get to this point. You've created a header, a
default data job, an initialization job, a scheduled job, and an S_define.
You've also had to set up an environment and trudge through trick-CP errors. The
tiny Trickless main() program may be looking short-n-sweet at this point! There
can't be anything more to do!?!  There is one more file to create to get the
cannonball out of the barrel and into the air.

### Simulation Input File
Every Trick simulation needs an input file. This input file will be simple (only
one line). In practice, input files can get ridiculously complex. The input file
is processed by Python. There is no need to recompile the simulation after
changing the input file. The file is interpreted.

```python
trick.stop(5.2)
```

**Listing 9 - Input File - input.py**

By convention, the input file is placed in a RUN_* directory.

```bash
% cd $HOME/trick_sims/SIM_cannon_analytic
% mkdir RUN_test
% cd RUN_test
% vi input.py <edit and save>
```

### Sim Execution
To run the simulation, simply execute the `S_main*exe`:

```bash
% cd $HOME/trick_sims/SIM_cannon_analytic
% ./S_main_*.exe RUN_test/input.py
```

If all is well, something similar to the following sample output will be
splashed on the terminal.

```
SIMULATION TERMINATED IN
  PROCESS: 0
  ROUTINE: Executive_loop_single_thread.cpp:98
  DIAGNOSTIC: Reached termination time

       SIMULATION START TIME:        0.000
        SIMULATION STOP TIME:        5.200
     SIMULATION ELAPSED TIME:        5.200
        ACTUAL CPU TIME USED:        0.176
       SIMULATION / CPU TIME:       29.491
     INITIALIZATION CPU TIME:        0.172
```

### What Happened?

Now what? The simulation has run? What did it do? In the immortal words of
Elmer Fudd, "Where did he go?" Why was it so fast? Where is the trajectory?

To get a peek into the simulation, you may, among other things, record data and
stripchart data while running real-time.

Continue to [Record Simulation Data](TutDataRecord)


|[Previous](TutBuildCompile)|[TOC](TutorialHome)|[Next](TutDataRecord)|
|---|---|---|