  // Triggers note release in subclass implementation.
  // Default empty noteOff implementation (subclasses override if needed).
  // Triggers note attack in subclass implementation.
  // Generates next audio sample frame from subclass implementation.
  // Graph drawing query dispatched to subclass implementation.
  // Default draw implementation (returns flat line 0.0f).
  // Query loop length from subclass implementation.
  // Default loop length implementation.
  // Query loop start position from subclass implementation.
  // Default loop start implementation.
  // Set loop start position in subclass implementation.
  // Default setLoopStart implementation.
  // Query voice count from subclass implementation.
  // Default voice count implementation (1 voice = monophonic).
  // Query playhead position for specified voice index.
  // Default playhead implementation (-1.0f = inactive).
  // Query Wavetable pointer from subclass implementation (nullptr by default).
  // Default getWavetable implementation (returns nullptr).
  // Query Wavetable morph position from subclass implementation (0.0f by default).
  // Default getWavetableMorph implementation.
  // Set XY pad coordinates in subclass implementation.
  // Default setXY implementation.
  // Query XY pad coordinates from subclass implementation.
  // Default getXY implementation.
  // Query XY control mapping name from subclass implementation.
  // Default getNameXY implementation.
  // Returns pointer to array of registered parameters.
  // Returns total count of declared parameters.
  // Utility helper: Calculates normalized parameter position in range [0.0, 1.0].