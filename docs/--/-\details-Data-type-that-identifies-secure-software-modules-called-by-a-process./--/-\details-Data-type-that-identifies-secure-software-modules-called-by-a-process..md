  // \details TZ Memory ID identifies an allocated memory slot.
  // Initialize secure context memory system
  // \return execution status (1: success, 0: error)
  // Allocate context memory for calling secure software modules in TrustZone
  // \param[in]  module   identifies software modules called from non-secure mode
  // \return value != 0 id TrustZone memory slot identifier
  // \return value 0    no memory available or internal error
  // Free context memory that was previously allocated with \ref TZ_AllocModuleContext_S
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)
  // Load secure context (called on RTOS thread context switch)
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)
  // Store secure context (called on RTOS thread context switch)
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)

  // \details TZ Memory ID identifies an allocated memory slot.
  // Initialize secure context memory system
  // \return execution status (1: success, 0: error)
  // Allocate context memory for calling secure software modules in TrustZone
  // \param[in]  module   identifies software modules called from non-secure mode
  // \return value != 0 id TrustZone memory slot identifier
  // \return value 0    no memory available or internal error
  // Free context memory that was previously allocated with \ref TZ_AllocModuleContext_S
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)
  // Load secure context (called on RTOS thread context switch)
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)
  // Store secure context (called on RTOS thread context switch)
  // \param[in]  id  TrustZone memory slot identifier
  // \return execution status (1: success, 0: error)