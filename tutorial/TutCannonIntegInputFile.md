### Update `input.py` File

Add the following line at the top of the file:

```python
dyn_integloop.getIntegrator(trick.Runge_Kutta_4, 4)
```

`dyn_integloop` is the name of your IntegLoop from the S_define.

`trick.Runge_Kutta_4` is the chosen integration algorithm.

The second argument is the number of variables that are to be integrated. There
are four variables for this simulation (pos[0], pos[1], vel[0], vel[1]).

|[Previous](TutCannonIntegSdefine)|[TOC](TutorialHome)|[Next:](TutCannonIntegRun)|
|---|---|---|