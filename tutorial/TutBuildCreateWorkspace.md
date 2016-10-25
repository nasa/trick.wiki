
## Cannonball Simulation with Trick, Create Workspace

![Cannon](tutorial/images/CannonInit.png)

**Figure 1 Cannonball**

Here is the same diagram and problem from the previous module.
Determine the trajectory of a cannonball that is fired from a cannon, with an
initial speed and initial angle. Assume no air friction. The only force acting
on the ball will be gravity.

## Cannonball Simulated Using Trick

This tutorial is all about writing simulations with Trick. Why not try that?!?
At this point you should have Trick installed on your computer. If not, see
section [Installing Trick](TutInstsallingTrick).

Going back to our Trick-less version we saw there were five parts:

1. data declarations,
2. data initialization,
3. initialization routines,
4. simulation executive, and
5. shutdown.

Here goes!  We shall begin writing a cannonball simulation using Trick.

### Creating A Directory System To Hold Simulation Source
We begin by creating a directory system to hold our simulation source code:

```bash
%  cd $HOME
%  mkdir -p trick_sims/SIM_cannon_analytic
%  mkdir -p trick_sims/SIM_cannon_analytic/models/cannon/src
%  mkdir -p trick_sims/SIM_cannon_analytic/models/cannon/include
```

Continue to create [Cannon Header File](TutBuildHeaders)

|[Previous](TutCannonballWithoutTrick)|[TOC](TutorialHome)|[Next: Cannon Header File](TutBuildHeaders)|
|---|---|---|