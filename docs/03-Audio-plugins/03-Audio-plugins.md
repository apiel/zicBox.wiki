
ZicHost take care to load and handle audio plugins. Each plugins have access to the 32 audio tracks buffer to manipulate them. Those plugins are called in loop in the same order as they have been instanciated. A plugin can be loaded multiple times under a different name, see `AUDIO_PLUGIN` configuration in previous section.


## Mixer

Mixer audio plugin is used to mix tracks together.

- `Mixer4` is a 4-track mixer.
- `Mixer8` is a 8-track mixer.
- `Mixer12` is a 12-track mixer.


By default, the mixing output goes to track 0.

And input tracks start at 1, then 2, 3, ....

**Config**:

- `TRACK_1: 1` to set track input 1 on track buffer 1.

- `TRACK_2: 2` to set track input 2 on track buffer 2.

- ...

- `TRACK_TARGET: 0` to set output to track 0.

- `DIVIDER: 0.5` to set a custom divider. By default, divider equals 1 divided by the number of tracks.

- `VALUE_1: 0.5` to set track 1 volume to 50%.

## Sequencer

Sequencer audio module can be used to sequence another audio plugin on 32 steps. Each step can be triggered by a condition:

- `---` - always
- `Pair` - every second step
- `4th` - every fourth step
- `6th` - every sixth step
- `8th` - every eighth step
- `Impair` - every impair step
- `1%` - 1% probability, meaning that it has 1 chance over 100 to be triggered
- `2%` - 2% probability
- `5%` - 5% probability
- `10%` - 10% probability
- `20%` - 20% probability
- `30%` - 30% probability
- `40%` - 40% probability
- `50%` - 50% probability
- `60%` - 60% probability
- `70%` - 70% probability
- `80%` - 80% probability
- `90%` - 90% probability
- `95%` - 95% probability
- `98%` - 98% probability
- `99%` - 99% probability


### Values

- `DETUNE` detuning all playing step notes by semitones

- `PATTERN` select the pattern to play

- `PLAY_STOP` toggle play/stop event

- `SELECTED_STEP` select the step to edit

- `STEP_VELOCITY` set selected step velocity

- `STEP_LENGTH` set selected step length

- `STEP_CONDITION` set selected step condition

- `STEP_NOTE` set selected step note

- `STEP_ENABLED` toggle selected step

## Tempo

Tempo audio module is responsible for clocking events. The main purpose is to send clock events to other plugins.
A good example is the sequencer.


### Values

- `BPM` in beats per minute

### Config file

- `BPM: 120.0` to set default beat per minute