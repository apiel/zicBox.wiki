  // Interrupt ID number data type
  // Initialize interrupt controller.
  // \return 0 on success, -1 on error.
  // Register interrupt handler.
  // \param[in]     irqn          interrupt ID number
  // \param[in]     handler       interrupt handler function address
  // \return 0 on success, -1 on error.
  // Get the registered interrupt handler.
  // \param[in]     irqn          interrupt ID number
  // \return registered interrupt handler function address.
  // Enable interrupt.
  // \param[in]     irqn          interrupt ID number
  // \return 0 on success, -1 on error.
  // Disable interrupt.
  // \param[in]     irqn          interrupt ID number
  // \return 0 on success, -1 on error.
  // Get interrupt enable state.
  // \param[in]     irqn          interrupt ID number
  // \return 0 - interrupt is disabled, 1 - interrupt is enabled.
  // Configure interrupt request mode.
  // \param[in]     irqn          interrupt ID number
  // \param[in]     mode          mode configuration
  // \return 0 on success, -1 on error.
  // Get interrupt mode configuration.
  // \param[in]     irqn          interrupt ID number
  // \return current interrupt mode configuration with optional IRQ_MODE_ERROR bit set.
  // Get ID number of current interrupt request (IRQ).
  // \return interrupt ID number.
  // Get ID number of current fast interrupt request (FIQ).
  // \return interrupt ID number.
  // Signal end of interrupt processing.
  // \param[in]     irqn          interrupt ID number
  // \return 0 on success, -1 on error.
  // Set interrupt pending flag.
  // \param[in]     irqn          interrupt ID number
  // \return 0 on success, -1 on error.
  // Get interrupt pending flag.
  // \param[in]     irqn          interrupt ID number
  // \return 0 - interrupt is not pending, 1 - interrupt is pending.
  // Clear interrupt pending flag.
  // \param[in]     irqn          interrupt ID number
  // \return 0 on success, -1 on error.
  // Set interrupt priority value.
  // \param[in]     irqn          interrupt ID number
  // \param[in]     priority      interrupt priority value
  // \return 0 on success, -1 on error.
  // Get interrupt priority.
  // \param[in]     irqn          interrupt ID number
  // \return current interrupt priority value with optional IRQ_PRIORITY_ERROR bit set.
  // Set priority masking threshold.
  // \param[in]     priority      priority masking threshold value
  // \return 0 on success, -1 on error.
  // Get priority masking threshold
  // \return current priority masking threshold value with optional IRQ_PRIORITY_ERROR bit set.
  // Set priority grouping field split point
  // \param[in]     bits          number of MSB bits included in the group priority field comparison
  // \return 0 on success, -1 on error.
  // Get priority grouping field split point
  // \return current number of MSB bits included in the group priority field comparison with
  //         optional IRQ_PRIORITY_ERROR bit set.