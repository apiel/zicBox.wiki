  // \note CAN BE CHANGED: \b osCMSIS_KERNEL identifies the underlying RTOS kernel and version number.
  // \note CAN BE CHANGED: \b osKernelSystemId identifies the underlying RTOS kernel.
  // \note CAN BE CHANGED: \b osFeature_xxx identifies RTOS features.
  // Priority values.
  // Entry point of a thread.
  // Entry point of a timer call back function.
  // Timer type.
  // Timeout value.
  // Status code values returned by CMSIS-RTOS functions.
  // Thread ID identifies the thread.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Timer ID identifies the timer.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Mutex ID identifies the mutex.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Semaphore ID identifies the semaphore.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Pool ID identifies the memory pool.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Message ID identifies the message queue.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Mail ID identifies the mail queue.
  // \note CAN BE CHANGED: \b implementation specific in every CMSIS-RTOS.
  // Thread Definition structure contains startup information of a thread.
  // \note CAN BE CHANGED: \b os_thread_def is implementation specific in every CMSIS-RTOS.
  // Timer Definition structure contains timer parameters.
  // \note CAN BE CHANGED: \b os_timer_def is implementation specific in every CMSIS-RTOS.
  // Mutex Definition structure contains setup information for a mutex.
  // \note CAN BE CHANGED: \b os_mutex_def is implementation specific in every CMSIS-RTOS.
  // Semaphore Definition structure contains setup information for a semaphore.
  // \note CAN BE CHANGED: \b os_semaphore_def is implementation specific in every CMSIS-RTOS.
  // Definition structure for memory block allocation.
  // \note CAN BE CHANGED: \b os_pool_def is implementation specific in every CMSIS-RTOS.
  // Definition structure for message queue.
  // \note CAN BE CHANGED: \b os_messageQ_def is implementation specific in every CMSIS-RTOS.
  // Definition structure for mail queue.
  // \note CAN BE CHANGED: \b os_mailQ_def is implementation specific in every CMSIS-RTOS.
  // Event structure contains detailed information about an event.
  // Initialize the RTOS Kernel for creating objects.
  // \return status code that indicates the execution status of the function.
  // Start the RTOS Kernel scheduler.
  // \return status code that indicates the execution status of the function.
  // Check if the RTOS kernel is already started.
  // \return 0 RTOS is not started, 1 RTOS is started.
  // Get the RTOS kernel system timer counter.
  // \return RTOS kernel system timer as 32-bit value 
  // The RTOS kernel system timer frequency in Hz.
  // \note Reflects the system timer setting and is typically defined in a configuration file.
  // Convert a microseconds value to a RTOS kernel system timer value.
  // \param         microsec     time value in microseconds.
  // \return time value normalized to the \ref osKernelSysTickFrequency
  // Create a Thread Definition with function, priority, and stack requirements.
  // \param         name          name of the thread function.
  // \param         priority      initial priority of the thread function.
  // \param         instances     number of possible thread instances.
  // \param         stacksz       stack size (in bytes) requirements for the thread function.
  // \note CAN BE CHANGED: The parameters to \b osThreadDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Access a Thread definition.
  // \param         name          name of the thread definition object.
  // \note CAN BE CHANGED: The parameter to \b osThread shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create a thread and add it to Active Threads and set it to state READY.
  // \param[in]     thread_def    thread definition referenced with \ref osThread.
  // \param[in]     argument      pointer that is passed to the thread function as start argument.
  // \return thread ID for reference by other functions or NULL in case of error.
  // Return the thread ID of the current running thread.
  // \return thread ID for reference by other functions or NULL in case of error.
  // Change priority of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadCreate or \ref osThreadGetId.
  // \param[in]     priority      new priority value for the thread function.
  // \return status code that indicates the execution status of the function.
  // Get current priority of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadCreate or \ref osThreadGetId.
  // \return current priority value of the specified thread.
  // Pass control to next thread that is in state \b READY.
  // \return status code that indicates the execution status of the function.
  // Terminate execution of a thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadCreate or \ref osThreadGetId.
  // \return status code that indicates the execution status of the function.
  // Set the specified Signal Flags of an active thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadCreate or \ref osThreadGetId.
  // \param[in]     signals       specifies the signal flags of the thread that should be set.
  // \return previous signal flags of the specified thread or 0x80000000 in case of incorrect parameters.
  // Clear the specified Signal Flags of an active thread.
  // \param[in]     thread_id     thread ID obtained by \ref osThreadCreate or \ref osThreadGetId.
  // \param[in]     signals       specifies the signal flags of the thread that shall be cleared.
  // \return previous signal flags of the specified thread or 0x80000000 in case of incorrect parameters or call from ISR.
  // Wait for one or more Signal Flags to become signaled for the current \b RUNNING thread.
  // \param[in]     signals       wait until all specified signal flags set or 0 for any single signal flag.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return event flag information or error code.
  // Wait for Timeout (Time Delay).
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue "time delay" value
  // \return status code that indicates the execution status of the function.
  // Wait for Signal, Message, Mail, or Timeout.
  // \param[in] millisec          \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out
  // \return event that contains signal, message, or mail information or error code.
  // Define a Timer object.
  // \param         name          name of the timer object.
  // \param         function      name of the timer call back function.
  // \note CAN BE CHANGED: The parameter to \b osTimerDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Access a Timer definition.
  // \param         name          name of the timer object.
  // \note CAN BE CHANGED: The parameter to \b osTimer shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a timer.
  // \param[in]     timer_def     timer object referenced with \ref osTimer.
  // \param[in]     type          osTimerOnce for one-shot or osTimerPeriodic for periodic behavior.
  // \param[in]     argument      argument to the timer call back function.
  // \return timer ID for reference by other functions or NULL in case of error.
  // Start or restart a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue "time delay" value of the timer.
  // \return status code that indicates the execution status of the function.
  // Stop a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerCreate.
  // \return status code that indicates the execution status of the function.
  // Delete a timer.
  // \param[in]     timer_id      timer ID obtained by \ref osTimerCreate.
  // \return status code that indicates the execution status of the function.
  // Define a Mutex.
  // \param         name          name of the mutex object.
  // \note CAN BE CHANGED: The parameter to \b osMutexDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Access a Mutex definition.
  // \param         name          name of the mutex object.
  // \note CAN BE CHANGED: The parameter to \b osMutex shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a Mutex object.
  // \param[in]     mutex_def     mutex definition referenced with \ref osMutex.
  // \return mutex ID for reference by other functions or NULL in case of error.
  // Wait until a Mutex becomes available.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Release a Mutex that was obtained by \ref osMutexWait.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexCreate.
  // \return status code that indicates the execution status of the function.
  // Delete a Mutex object.
  // \param[in]     mutex_id      mutex ID obtained by \ref osMutexCreate.
  // \return status code that indicates the execution status of the function.
  // Define a Semaphore object.
  // \param         name          name of the semaphore object.
  // \note CAN BE CHANGED: The parameter to \b osSemaphoreDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Access a Semaphore definition.
  // \param         name          name of the semaphore object.
  // \note CAN BE CHANGED: The parameter to \b osSemaphore shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a Semaphore object.
  // \param[in]     semaphore_def semaphore definition referenced with \ref osSemaphore.
  // \param[in]     count         maximum and initial number of available tokens.
  // \return semaphore ID for reference by other functions or NULL in case of error.
  // Wait until a Semaphore token becomes available.
  // \param[in]     semaphore_id  semaphore object referenced with \ref osSemaphoreCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return number of available tokens, or -1 in case of incorrect parameters.
  // Release a Semaphore token.
  // \param[in]     semaphore_id  semaphore object referenced with \ref osSemaphoreCreate.
  // \return status code that indicates the execution status of the function.
  // Delete a Semaphore object.
  // \param[in]     semaphore_id  semaphore object referenced with \ref osSemaphoreCreate.
  // \return status code that indicates the execution status of the function.
  // \brief Define a Memory Pool.
  // \param         name          name of the memory pool.
  // \param         no            maximum number of blocks (objects) in the memory pool.
  // \param         type          data type of a single block (object).
  // \note CAN BE CHANGED: The parameter to \b osPoolDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // \brief Access a Memory Pool definition.
  // \param         name          name of the memory pool
  // \note CAN BE CHANGED: The parameter to \b osPool shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a Memory Pool object.
  // \param[in]     pool_def      memory pool definition referenced with \ref osPool.
  // \return memory pool ID for reference by other functions or NULL in case of error.
  // Allocate a memory block from a Memory Pool.
  // \param[in]     pool_id       memory pool ID obtain referenced with \ref osPoolCreate.
  // \return address of the allocated memory block or NULL in case of no memory available.
  // Allocate a memory block from a Memory Pool and set memory block to zero.
  // \param[in]     pool_id       memory pool ID obtain referenced with \ref osPoolCreate.
  // \return address of the allocated memory block or NULL in case of no memory available.
  // Return an allocated memory block back to a Memory Pool.
  // \param[in]     pool_id       memory pool ID obtain referenced with \ref osPoolCreate.
  // \param[in]     block         address of the allocated memory block to be returned to the memory pool.
  // \return status code that indicates the execution status of the function.
  // \brief Create a Message Queue Definition.
  // \param         name          name of the queue.
  // \param         queue_sz      maximum number of messages in the queue.
  // \param         type          data type of a single message element (for debugger).
  // \note CAN BE CHANGED: The parameter to \b osMessageQDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // \brief Access a Message Queue Definition.
  // \param         name          name of the queue
  // \note CAN BE CHANGED: The parameter to \b osMessageQ shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a Message Queue object.
  // \param[in]     queue_def     message queue definition referenced with \ref osMessageQ.
  // \param[in]     thread_id     thread ID (obtained by \ref osThreadCreate or \ref osThreadGetId) or NULL.
  // \return message queue ID for reference by other functions or NULL in case of error.
  // Put a Message to a Queue.
  // \param[in]     queue_id      message queue ID obtained with \ref osMessageCreate.
  // \param[in]     info          message information.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return status code that indicates the execution status of the function.
  // Get a Message from a Queue or timeout if Queue is empty.
  // \param[in]     queue_id      message queue ID obtained with \ref osMessageCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return event information that includes status code.
  // \brief Create a Mail Queue Definition.
  // \param         name          name of the queue.
  // \param         queue_sz      maximum number of mails in the queue.
  // \param         type          data type of a single mail element.
  // \note CAN BE CHANGED: The parameter to \b osMailQDef shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // \brief Access a Mail Queue Definition.
  // \param         name          name of the queue
  // \note CAN BE CHANGED: The parameter to \b osMailQ shall be consistent but the
  //       macro body is implementation specific in every CMSIS-RTOS.
  // Create and Initialize a Mail Queue object.
  // \param[in]     queue_def     mail queue definition referenced with \ref osMailQ.
  // \param[in]     thread_id     thread ID (obtained by \ref osThreadCreate or \ref osThreadGetId) or NULL.
  // \return mail queue ID for reference by other functions or NULL in case of error.
  // Allocate a memory block for mail from a mail memory pool.
  // \param[in]     queue_id      mail queue ID obtained with \ref osMailCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out
  // \return pointer to memory block that can be filled with mail or NULL in case of error.
  // Allocate a memory block for mail from a mail memory pool and set memory block to zero.
  // \param[in]     queue_id      mail queue ID obtained with \ref osMailCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out
  // \return pointer to memory block that can be filled with mail or NULL in case of error.
  // Put a Mail into a Queue.
  // \param[in]     queue_id      mail queue ID obtained with \ref osMailCreate.
  // \param[in]     mail          pointer to memory with mail to put into a queue.
  // \return status code that indicates the execution status of the function.
  // Get a Mail from a Queue or timeout if Queue is empty.
  // \param[in]     queue_id      mail queue ID obtained with \ref osMailCreate.
  // \param[in]     millisec      \ref CMSIS_RTOS_TimeOutValue or 0 in case of no time-out.
  // \return event information that includes status code.
  // Free a memory block by returning it to a mail memory pool.
  // \param[in]     queue_id      mail queue ID obtained with \ref osMailCreate.
  // \param[in]     mail          pointer to memory block that was obtained with \ref osMailGet.
  // \return status code that indicates the execution status of the function.