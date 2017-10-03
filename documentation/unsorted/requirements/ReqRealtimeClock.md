# Realtime Clock Requirements

1. Trick shall provide a framework to use a real-time clock source.

1. The framework shall provide a base real-time clock class that provides
an interface to initialize the clock

1. The framework shall provide a base real-time clock class that provides
an interface to return the current time

1. The framework shall provide a base real-time clock class that provides
an interface to reset the clock

1. The framework shall provide a base real-time clock class that provides
an interface to wait/spin on the clock to reach a requested time

1. The framework shall provide a base real-time clock class that provides
an interface to stop the clock

1. Trick shall provide a real-time clock based on the system gettimeofday
clock (GetTimeofDay Clock).

