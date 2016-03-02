# Under Construction!

I just want to know how to do things in the input file:

## Simulation Controls
```python
# Set a simulation stop time
trick.stop(<time>)
# Set a initial simulation time.
trick.exec_set_time(<time>)

# Set the software frame
trick.exec_set_software_frame(<time>)
# Set the software frame while in freeze mode
trick.exec_set_freeze_frame(<time>)

# Process a string of commands at a later simulation time
trick.add_read(<time>,"<command string>") 


```
## Checkpointing
```python
# Save a checkpoint before the initialization jobs execute
trick.checkpoint_pre_init(True|False)
# Save a checkpoint after the initialization jobs execute
trick.checkpoint_post_init(True|False)
# Save a checkpoint when the simulation ends
trick.checkpoint_end(True|False)
# Save a checkpoint at a time in the future
trick.checkpoint(<time>)
# Save a checkpoint now
trick.checkpoint()
```

## Data Recording:

## Realtime

## Thread Control
```python
# Sets the thread rendezvous cycle time
trick.exec_set_thread_amf_cycle_time(<thread_id>, <cycle_time>)
# Sets the thread rendezvous cycle time (same as exec_set_thread_amf_cycle_time)
trick.exec_set_thread_async_cycle_time(<thread_id>, <cycle_time>)
# Wait for asynchronous thread to complete before terminating simulation
trick.exec_set_thread_async_wait(<thread_id>, <cycle>)
# Assign thread to run on specific processor
trick.exec_set_thread_cpu_affinity(<thread_id>, <cpu_num>)
# Set thread execution priority
trick.exec_set_thread_priority(<thread_id>, <priority>)
# Set thread rendezvous type
trick.exec_set_thread_process_type(<thread_id>, trick.PROCESS_TYPE_SCHEDULED | trick.PROCESS_TYPE_AMF_CHILD | trick.PROCESS_TYPE_ASYNC_CHILD)

# enable/disable a thread.  Not widely used.
trick.exec_set_thread_enabled(<thread_id>, True|False)

# Deprecated
trick.exec_set_thread_rt_semaphores(<thread_id>, True|False) 
```

