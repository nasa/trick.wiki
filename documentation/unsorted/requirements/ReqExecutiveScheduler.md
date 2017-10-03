# Scheduler Requirements

## Simulation Time
1. Trick shall track simulation elapsed time by an integer count of tics/second
1. Trick shall initialize simulation elapsed time after all initialization class jobs have completed.
1. Trick shall increment simulation elapsed time to the next lowest job call time greater than
   the current simulation time after all jobs at the current simulation time
   have completed.

## Modes
1. Trick shall provide an initialization mode
1. Trick shall provide a run mode
1. Trick shall provide a freeze mode
1. Trick shall provide an exit mode
1. Trick shall provide a mode command to transition to Freeze
1. Trick shall provide a mode command to transition to Run
1. Trick shall provide a mode command to transition to Shutdown

## Jobs
1. Trick shall provide a method for adding simulation objects to the
   scheduler prior to execution.
1. Trick shall order jobs by job_class, then phase, then sim_object id, then job_id

## Periodic Jobs
1. Trick shall execute periodic scheduled jobs during simulation
   run mode (all scheduled types)
1. Trick shall execute periodic freeze jobs during simulation
   freeze mode (freeze)
1. Trick shall execute periodic scheduled jobs during simulation run mode at the end
   of a settable software_frame  (end_of_frame)
1. Trick shall assign the initial call time for a periodic job to the
   current simulation time + job offset.
1. Trick shall reschedule subsequent job call times for a periodic job to the
   current simulation time + job cycle.

## Discrete Jobs
1. Trick shall execute discrete job execution scheduling on simulation startup
   (default_data)
1. Trick shall execute discrete job execution scheduling during simulation
   initialization (initialization)
1. Trick shall execute of discrete job execution scheduling upon entering simulation
   freeze (freeze_init)
1. Trick shall execute of discrete job execution scheduling upon exiting simulation
   freeze (unfreeze)
1. Trick shall execute discrete job execution scheduling during simulation
   termination (shutdown)

## Instrumentation Jobs
1. Trick shall provide a method for inserting a job before each initialization
   and each scheduled job within a simulation.
1. Trick shall provide a method for inserting a job before a single initialization
   or scheduled job within a simulation.
1. Trick shall provide a method for inserting a job after each initialization
   and each scheduled job within a simulation.
1. Trick shall provide a method for inserting a job after a single initialization
   or scheduled job within a simulation.
1. Trick shall provide a method for removing instrumentation job(s).

## Threads
1. Trick shall support single threaded execution during all modes of operation
1. Trick shall support multiple threads of execution during run mode.
1. Trick shall support child threads that synchronize execution with each time step of the parent thread
   (synchronous thread)
1. Trick shall support child threads that does not synchronize execution with the parent thread.  Thread
   jobs are restarted at next available time step from the master thread.  (asynchronous thread)
1. Trick shall support child threads that does synchronizes execution with the parent thread at a specified
   interval. This interval may be greater than a time step in the parent thread (asynchronous must finish (AMF) thread)
1. Trick shall spawn enough threads to accomodate jobs listed within the S_define file
1. Trick shall provide inter-thread job dependencies.  This ensures
   pre-requesite jobs are completed before current job execution.
1. Trick shall terminate simulation execution if a child thread exits

## Signals
1. Trick shall assign signal handlers to attempt a graceful shutdown of the
   simulation when the following signals occur: SIGINT, SIGTERM, SIGBUS, SIGSEGV, SIGFPE
1. Trick shall assign signal handlers to handle the SIGCHLD signal
1. Trick shall attempt to terminate the simulation gracefully when a
   SIGTERM, SIGBUS, or SIGSEGV signal is caught.  Program corruption at this point
   may be too great to complete this requirement, hence "attempt".
1. Trick shall allow the user to assign the system default signal handlers for the signals
   SIGBUS, SIGSEGV, or SIGFPE signals.

