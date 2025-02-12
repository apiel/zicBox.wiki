
> [!NOTE]
> Generic config are configs that can be used by any plugin. This must be passed after a plugin has been defined.


- `MIDI_CC: CUTOFF b0 4c xx` assign a midi CC command to a given plugin value (this is a generic config).

- `MIDI_CHANNEL: 1` assign a midi channel to a given plugin for a note on/off (this is a generic config).

- `TRACK_MIDI_CHANNEL: track channel` assign a midi channel to a given track for a note on/off, e.g. `TRACK_MIDI_CHANNEL: 1 2`

> Find an example on how to use the host embedded in your own application: `use_host_demo.cpp`.
