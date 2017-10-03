# Realtime Synchronization Requirements

1. Trick shall be capable of synchronizing simulation time to a
real-time clock.

1. Trick shall be capable of running non-real-time.

1. Trick shall provide the capability to switch between real-time and
non-real-time execution.

1. Trick shall detect when the current simulation job execution frame
takes longer than the real-time frame (overrun).

1. Trick shall provide the option to respond to simulation overruns by
continuing to next frame of execution,

1. Trick shall provide the option to respond to simulation overruns by
freezing

1. Trick shall provide the option to respond to simulation overruns by
terminating

1. The overrun criteria to cause a response shall be either:
A single large overrun of a user specified size (in seconds), or
a user specified number of overruns is detected

1. Trick shall detect when the current simulation job execution frame is
equal to or shorter than the real-time frame (underrun).

1. Trick shall wait for real-time to catch up to the
simulation time before starting the next frame of execution during an underrun.

1. Trick shall provide the option to release the processor (sleep) during
an underrun.

