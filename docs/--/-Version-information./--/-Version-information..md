  // Kernel state.
  // Thread state.
  // Priority values.
  // Entry point of a thread.
  // Timer callback function.
  // Timer type.
  // Status code values returned by CMSIS-RTOS functions.
  // \details Thread ID identifies the thread.
  // \details Timer ID identifies the timer.
  // \details Event Flags ID identifies the event flags.
  // \details Mutex ID identifies the mutex.
  // \details Semaphore ID identifies the semaphore.
  // \details Memory Pool ID identifies the memory pool.
  // \details Message Queue ID identifies the message queue.
  // \details Data type that identifies secure software modules called by a process.
  // Attributes structure for thread.
  // Attributes structure for timer.
  // Attributes structure for event flags.
  // Attributes structure for mutex.
  // Attributes structure for semaphore.
  // Attributes structure for memory pool.
  // Attributes structure for message queue.
  // Initialize the RTOS Kernel.
  // \return status code that indicates the execution status of the function.
  //  Get RTOS Kernel Information.
  // \param[out]    version       pointer to buffer for retrieving version information.
  // \param[out]    id_buf        pointer to buffer for retrieving kernel identification string.
  // \param[in]     id_size       size of buffer for kernel identification string.
  // \return status code that indicates the execution status of the function.
  // Get the current RTOS Kernel state.
  // \return current RTOS Kernel state.
  // Start the RTOS Kernel scheduler.
  // \return status code that indicates the execution status of the function.
  // Lock the RTOS Kernel scheduler.
  // \return previous lock state (1 - locked, 0 - not locked, error code if negative).
  // Unlock the RTOS Kernel scheduler.
  // \return previous lock state (1 - locked, 0 - not locked, error code if negative).
  // Restore the RTOS Kernel scheduler lock state.
  // \param[in]     lock          lock state obtained by \ref osKernelLock or \ref osKernelUnlock.
  // \return new lock state (1 - locked, 0 - not locked, error code if negative).
  // Suspend the RTOS Kernel scheduler.
  // \return time in ticks, for how long the system can sleep or power-down.
  // Resume the RTOS Kernel scheduler.
  // \param[in]     sleep_ticks   time in ticks for how long the system was in sleep or power-down mode.
  // Get the RTOS kernel tick count.
  // \return RTOS kernel current tick count.
  // Get the RTOS kernel tick frequency.
  // \return frequency of the kernel tick in hertz, i.e. kernel ticks per second.
  // Get the RTOS kernel system timer count.
  // \return RTOS kernel current system timer count as 32-bit value.
  // Get the RTOS kernel system timer frequency.
  // \return frequency of the system timer in hertz, i.e. timer ticks per second.
  // Create a thread and add it to Active Threads.
  // \param[in]     func          thread function.
  // \param[in]     argument      pointer that is passed to the thread function as start argument.
  // \param[in]     attr          thread attributes; NULL: default values.
  // \return thread ID for reference by other functions or NULL in case of error.
  // Get name of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return name as null-terminated string.
  // Return the thread ID of the current running thread.
  // \return thread ID for reference by other functions or NULL in case of error.
  // Get current thread state of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return current thread state of the specified thread.
  // Get stack size of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return stack size in bytes.
  // Get available stack space of a thread based on stack watermark recording during execution.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return remaining stack space in bytes.
  // Change priority of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \param[in]     priority      new priority value for the thread function.
  // \return status code that indicates the execution status of the function.
  // Get current priority of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return current priority value of the specified thread.
  // Pass control to next thread that is in state \b READY.
  // \return status code that indicates the execution status of the function.
  // Suspend execution of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Resume execution of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Detach a thread (thread storage can be reclaimed when thread terminates).
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Wait for specified thread to terminate.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Terminate execution of current running thread.
  // Terminate execution of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Get number of active threads.
  // \return number of active threads.
  // Enumerate active threads.
  // \param[out]    thread_array  pointer to array for retrieving thread IDs.
  // \param[in]     array_items   maximum number of items in array for retrieving thread IDs.
  // \return number of enumerated threads.
  // Set the specified Thread Flags of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadNew or \ref osThreadGetId.
  // \param[in]     flags         specifies the flags of the thread that shall be set.
  // \return thread flags after setting or error code if highest bit set.
  // Clear the specified Thread Flags of current running thread.
  // \param[in]     flags         specifies the flags of the thread that shall be cleared.
  // \return thread flags before clearing or error code if highest bit set.
  // Get the current Thread Flags of current running thread.
  // \return current thread flags.
  // Wait for one or more Thread Flags of the current running thread to become signaled.
  // \param[in]     flags         specifies the flags to wait for.
  // \param[in]     options       specifies flags options (osFlagsXxxx).
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return thread flags before clearing or error code if highest bit set.
  // Wait for Timeout (Time Delay).
  // \param[in]     ticks         \ref CMSIS_RTOS_TimeOutValue "time ticks" value
  // \return status code that indicates the execution status of the function.
  // Wait until specified time.
  // \param[in]     ticks         absolute time in ticks
  // \return status code that indicates the execution status of the function.
  // Create and Initialize a timer.
  // \param[in]     func          function pointer to callback function.
  // \param[in]     type          \ref osTimerOnce for one-shot or \ref osTimerPeriodic for periodic behavior.
  // \param[in]     argument      argument to the timer callback function.
  // \param[in]     attr          timer attributes; NULL: default values.
  // \return timer ID for reference by other functions or NULL in case of error.
  // Get name of a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerNew.
  // \return name as null-terminated string.
  // Start or restart a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerNew.
  // \param[in]     ticks         \ref CMSIS_RTOS_TimeOutValue "time ticks" value of the timer.
  // \return status code that indicates the execution status of the function.
  // Stop a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerNew.
  // \return status code that indicates the execution status of the function.
  // Check if a timer is running.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerNew.
  // \return 0 not running, 1 running.
  // Delete a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerNew.
  // \return status code that indicates the execution status of the function.
  // Create and Initialize an Event Flags object.
  // \param[in]     attr          event flags attributes; NULL: default values.
  // \return event flags ID for reference by other functions or NULL in case of error.
  // Get name of an Event Flags object.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \return name as null-terminated string.
  // Set the specified Event Flags.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \param[in]     flags         specifies the flags that shall be set.
  // \return event flags after setting or error code if highest bit set.
  // Clear the specified Event Flags.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \param[in]     flags         specifies the flags that shall be cleared.
  // \return event flags before clearing or error code if highest bit set.
  // Get the current Event Flags.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \return current event flags.
  // Wait for one or more Event Flags to become signaled.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \param[in]     flags         specifies the flags to wait for.
  // \param[in]     options       specifies flags options (osFlagsXxxx).
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return event flags before clearing or error code if highest bit set.
  // Delete an Event Flags object.
  // \param[in]     ef_id         event flags ID obtained by \ref osEventFlagsNew.
  // \return status code that indicates the execution status of the function.
  // Create and Initialize a Mutex object.
  // \param[in]     attr          mutex attributes; NULL: default values.
  // \return mutex ID for reference by other functions or NULL in case of error.
  // Get name of a Mutex object.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexNew.
  // \return name as null-terminated string.
  // Acquire a Mutex or timeout if it is locked.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexNew.
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Release a Mutex that was acquired by \ref osMutexAcquire.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexNew.
  // \return status code that indicates the execution status of the function.
  // Get Thread which owns a Mutex object.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexNew.
  // \return thread ID of owner thread or NULL when mutex was not acquired.
  // Delete a Mutex object.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexNew.
  // \return status code that indicates the execution status of the function.
  // Create and Initialize a Semaphore object.
  // \param[in]     max_count     maximum number of available tokens.
  // \param[in]     initial_count initial number of available tokens.
  // \param[in]     attr          semaphore attributes; NULL: default values.
  // \return semaphore ID for reference by other functions or NULL in case of error.
  // Get name of a Semaphore object.
  // \param[in]     semaphore_id  semaphore ID obtained by \ref osSemaphoreNew.
  // \return name as null-terminated string.
  // Acquire a Semaphore token or timeout if no tokens are available.
  // \param[in]     semaphore_id  semaphore ID obtained by \ref osSemaphoreNew.
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Release a Semaphore token up to the initial maximum count.
  // \param[in]     semaphore_id  semaphore ID obtained by \ref osSemaphoreNew.
  // \return status code that indicates the execution status of the function.
  // Get current Semaphore token count.
  // \param[in]     semaphore_id  semaphore ID obtained by \ref osSemaphoreNew.
  // \return number of tokens available.
  // Delete a Semaphore object.
  // \param[in]     semaphore_id  semaphore ID obtained by \ref osSemaphoreNew.
  // \return status code that indicates the execution status of the function.
  // Create and Initialize a Memory Pool object.
  // \param[in]     block_count   maximum number of memory blocks in memory pool.
  // \param[in]     block_size    memory block size in bytes.
  // \param[in]     attr          memory pool attributes; NULL: default values.
  // \return memory pool ID for reference by other functions or NULL in case of error.
  // Get name of a Memory Pool object.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return name as null-terminated string.
  // Allocate a memory block from a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return address of the allocated memory block or NULL in case of no memory is available.
  // Return an allocated memory block back to a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \param[in]     block         address of the allocated memory block to be returned to the memory pool.
  // \return status code that indicates the execution status of the function.
  // Get maximum number of memory blocks in a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return maximum number of memory blocks.
  // Get memory block size in a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return memory block size in bytes.
  // Get number of memory blocks used in a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return number of memory blocks used.
  // Get number of memory blocks available in a Memory Pool.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return number of memory blocks available.
  // Delete a Memory Pool object.
  // \param[in]     mp_id         memory pool ID obtained by \ref osMemoryPoolNew.
  // \return status code that indicates the execution status of the function.
  // Create and Initialize a Message Queue object.
  // \param[in]     msg_count     maximum number of messages in queue.
  // \param[in]     msg_size      maximum message size in bytes.
  // \param[in]     attr          message queue attributes; NULL: default values.
  // \return message queue ID for reference by other functions or NULL in case of error.
  // Get name of a Message Queue object.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return name as null-terminated string.
  // Put a Message into a Queue or timeout if Queue is full.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \param[in]     msg_ptr       pointer to buffer with message to put into a queue.
  // \param[in]     msg_prio      message priority.
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Get a Message from a Queue or timeout if Queue is empty.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \param[out]    msg_ptr       pointer to buffer for message to get from a queue.
  // \param[out]    msg_prio      pointer to buffer for message priority or NULL.
  // \param[in]     timeout       \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Get maximum number of messages in a Message Queue.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return maximum number of messages.
  // Get maximum message size in a Memory Pool.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return maximum message size in bytes.
  // Get number of queued messages in a Message Queue.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return number of queued messages.
  // Get number of available slots for messages in a Message Queue.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return number of available slots for messages.
  // Reset a Message Queue to initial empty state.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return status code that indicates the execution status of the function.
  // Delete a Message Queue object.
  // \param[in]     mq_id         message queue ID obtained by \ref osMessageQueueNew.
  // \return status code that indicates the execution status of the function.

  // IRQ Handler.
  // Setup OS Tick timer to generate periodic RTOS Kernel Ticks
  // \param[in]     freq         tick frequency in Hz
  // \param[in]     handler      tick IRQ handler
  // \return 0 on success, -1 on error.
  // Enable OS Tick timer interrupt
  // Disable OS Tick timer interrupt
  // Acknowledge execution of OS Tick timer interrupt
  // Get OS Tick timer IRQ number
  // \return OS Tick IRQ number
  // Get OS Tick timer clock frequency
  // \return OS Tick timer clock frequency in Hz
  // Get OS Tick timer interval reload value
  // \return OS Tick timer interval reload value
  // Get OS Tick timer counter value
  // \return OS Tick timer counter value
  // Get OS Tick timer overflow status
  // \return OS Tick overflow status (1 - overflow, 0 - no overflow).