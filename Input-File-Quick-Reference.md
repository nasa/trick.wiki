# Under Construction!

I just want to know how to do things in the input file:

# Simulation Controls
```python
trick.stop(<time>)
```

# Checkpointing
```python
trick.checkpoint_pre_init(True|False)
trick.checkpoint_post_init(True|False)
trick.checkpoint_end(True|False)
trick.checkpoint(<time>)
```

# Data Recording:

# Realtime

# Thread Control
```python
# Sets the thread rendezvous cycle time
trick.exec_set_thread_amf_cycle_time(<thread_id>, <cycle_time>)
# Sets the thread rendezvous cycle time (same as exec_set_thread_amf_cycle_time)
trick.exec_set_thread_async_cycle_time(<thread_id>, <cycle_time>)
# Wait for asynchronous thread to complete before terminating simulation
trick.exec_set_thread_async_wait(<thread_id>, <cycle>)
trick.exec_set_thread_rt_semaphores( 

# enable/disable a thread.  Not widely used.
trick.exec_set_thread_enabled(<thread_id>, 0|1)
```

