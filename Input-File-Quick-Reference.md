# Under Construction!

I just want to know how to do things in the input file:

## Simulation Controls
```python
# Set a simulation stop time. default 9x10e18
trick.stop(<time>)
# Set a initial simulation time. default 0.0
trick.exec_set_time(<time>)

# Start simulation in freeze mode. default False
trick.exec_set_freeze_command(True|False)
# Freeze only when simulation reaches end of software frame. default False
trick.exec_set_freeze_on_frame_boundary(True|False)
# Set <CTRL-C> to toggle sim to freeze/run. default False
trick.exec_set_enable_freeze(True|False)

# Set the software frame. default 1.0
trick.exec_set_software_frame(<time>)
# Set the software frame while in freeze mode. default 1.0
trick.exec_set_freeze_frame(<time>)

# Process a string of commands at a later simulation time
trick.add_read(<time>,"<command string>") 
```

## SimObject and Job control
```python
# Turn a simobject on/off
trick.exec_set_sim_object_on_off(<sim_object_name>, True|False)
<sim_object>.enable()
<sim_object>.disable()
# Turn a job on/off.  If jobs have the same name in a sim_object they will be numbered with an instance_num.  instance_num starts at 0.  Unique job names will have isntance_num = 0  
trick.exec_set_job_onoff(<job_name>, <instance_num>, True|False)
# Set a job cycle
trick.exec_set_job_cycle(<job_name>, <instance_num>, <cycle>)
```

## Debugging
```python
# Attach a debugger to the process if a signal is caught. default False
trick.exec_set_attach_debugger(True|False)
# Debugger command to use when attaching. default "gdb"
trick.exec_set_debugger_command(<command_string>)
# Trap SIGBUS signals. default True
trick.exec_set_trap_sigbus(True|False)
# Trap SIGFPE signals. default False
trick.exec_set_trap_sigfpe(True|False)
# Trap SIGSEGV signals. default True
trick.exec_set_trap_sigsegv(True|False)
```

## Checkpointing
```python
# Save a checkpoint before the initialization jobs execute. default False
trick.checkpoint_pre_init(True|False)
# Save a checkpoint after the initialization jobs execute. default False
trick.checkpoint_post_init(True|False)
# Save a checkpoint when the simulation ends. default False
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
# Sets the thread rendezvous cycle time. default 1.0
trick.exec_set_thread_amf_cycle_time(<thread_id>, <cycle_time>)
# Sets the thread rendezvous cycle time (same as exec_set_thread_amf_cycle_time). default 1.0
trick.exec_set_thread_async_cycle_time(<thread_id>, <cycle_time>)
# Wait for asynchronous thread to complete before terminating simulation. default False
trick.exec_set_thread_async_wait(<thread_id>, True|False)
# Assign thread to run on specific processor. default None
trick.exec_set_thread_cpu_affinity(<thread_id>, <cpu_num>)
# Set thread execution priority. default 0
trick.exec_set_thread_priority(<thread_id>, <priority>)
# Set thread rendezvous type. default trick.PROCESS_TYPE_SCHEDULED
# <process_type> = trick.PROCESS_TYPE_SCHEDULED | trick.PROCESS_TYPE_AMF_CHILD | trick.PROCESS_TYPE_ASYNC_CHILD
trick.exec_set_thread_process_type(<thread_id>, <process_type>)

# enable/disable a thread.  Not widely used.
trick.exec_set_thread_enabled(<thread_id>, True|False)

# Deprecated
trick.exec_set_thread_rt_semaphores(<thread_id>, True|False) 
```

