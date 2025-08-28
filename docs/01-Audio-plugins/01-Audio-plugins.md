
ZicHost take care to load and handle audio plugins. Each plugins have access to the 32 audio tracks buffer to manipulate them. Those plugins are called in loop in the same order as they have been instanciated. A plugin can be loaded multiple times under a different name, see `AUDIO_PLUGIN` configuration in previous section.


## AudioInputAlsa

AudioInputAlsa plugin is used to read audio input from ALSA.

**Value**:
- `DEVICE: name` to set input device name. If not defined, default device will be used.

## AudioInputPulse

AudioInputPulse plugin is used to read audio input from PulseAudio.

**Value**:
- `DEVICE: name` to set input device name. If not defined, default device will be used.

## AudioOutputAlsa

AudioOutputAlsa plugin is used to write audio output to ALSA.

**Value**:
- `DEVICE: name` to set output device name. If not defined, default device will be used.

## AudioOutputPulse

AudioOutputPulse plugin is used to write audio output to PulseAudio.

**Value**:
- `DEVICE: name` to set output device name. If not defined, default device will be used.

## AudioSpectrogram

AudioSpectrogram plugin is used to keep track of audio buffer.
**Data ID**:
- `BUFFER` return a representation of the current audio track

## EffectBandIsolatorFx
- `FREQ` set the center frequency of the effect.
- `RANGE` set the range of the effect.
- `FX_TYPE` select the effect.
- `FX_AMOUNT` set the effect amount.
- `MIX` set the effect mix vs the original signal.
- `ENV_SENS` set the envelope sensitivity.

## EffectDelay

EffectDelay plugin is used to apply delay or reverb effect on audio buffer.

> [!NOTE]
> - `TODO` load/save different kind of delay and reverb from a config file
> - `TODO` add lfo on time ratio
**Values**:
- Delay has 8 voices
  - `AMPLITUDE_0` to set amplitude on voice 0.
  - `AMPLITUDE_1` to set amplitude on voice 1.
  - ...
  - `FEEDBACK_0` to set feedback on voice 0.
  - `FEEDBACK_1` to set feedback on voice 1.
  - ...
  - `TIME_0` to set time ratio for voice 0.
  - `TIME_1` to set time ratio for voice 1.
  - ...
- `TIME_RATIO` to modulate time ratio for all voices.
- `MASTER_AMPLITUDE` to set master amplitude.
- `VOICE_EDIT` select the step to edit
- `VOICE_AMPLITUDE` to set amplitude on selected voice.
- `VOICE_FEEDBACK` to set feedback on selected voice.
- `VOICE_SEC` to set sec on selected voice.
- `CUTOFF` to set cutoff on delay buffer.
- `RESONANCE` to set resonance on delay buffer.
- `FILTER_TYPE` to set filter mode.

## EffectDistortion

EffectDistortion plugin is used to apply distortion effect on audio buffer.
**Values**:
- `DRIVE` to set drive.
- `DRIVE2` to set drive2.
- `GAIN_RATIO` to set makeup gain.
- `DB` to set the clipping level threshold.
- `ENABLED` to enable the effect.

## EffectDistortion2

EffectDistortion2 plugin is used to apply distortion effect on audio buffer.
**Values**:
- `LEVEL` to set distortion mix level.
- `DRIVE` to set distortion drive.
- `COMPRESS` to set distortion compression.
- `BASS` to set bass boost.
- `WAVESHAPE` to set waveshape.

## EffectFilter

EffectFilter is a simple resonant filter.
**Values**:
- `FILTER_TYPE` Select filter type.
- `FILTER_CUTOFF` set the filter cutoff frequency.
- `FILTER_RESONANCE` set the filter resonance.

## EffectFilterMultiMode

EffectFilterMultiMode plugin is used to apply filter effect on audio buffer.
Cutoff frequency will switch from low pass filter to high pass filter when reaching 50%.
**Values**:
- `CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `RESONANCE` to set resonance.

## EffectFilterMultiModeMix

EffectFilterMultiModeMix plugin is used to apply filter effect on audio buffer.
Cutoff frequency mixing from low pass filter to high pass filter.
**Values**:
- `CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `RESONANCE` to set resonance.

## EffectFilterMultiModeMoog

EffectFilterMultiModeMoog plugin is used to apply a simulation of the Moog filter on audio buffer.
Cutoff frequency will switch from low pass filter to high pass filter when reaching 50%.
**Values**:
- `CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `RESONANCE` to set resonance.

## EffectFilteredMultiFx
**Values**:
- `CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `RESONANCE` to set resonance.
- `FX_TYPE` select the effect.
- `FX_AMOUNT` set the effect amount.
- `FEEDBACK` to set feedback.
- `MIX` set the effect mix vs the original signal.

## EffectGainVolume

EffectGainVolume plugin is used to apply gain and volume on audio buffer.
**Values**:
- `VOLUME` to set volume.
- `GAIN` to set gain.

## EffectGrain

EffectGrain plugin is used to apply granular effect to a buffer audio.
**Values**:
- `LENGTH` set the duration of the grain.
- `DENSITY` set the density of the effect, meaning how many grains are played at the same time.
- `DENSITY_DELAY` set the delay between each grains.
- `ENVELOP` set the envelop of the grains.
- `PITCH` Modulate the pitch.
- `DELAY_RANDOMIZE` set the density delay randomize. If randomize is set, the density starting delay is random and while change on each sustain loop.
- `PITCH_RANDOMIZE` set the pitch randomize. If randomize is set, the pitch is random and while change on each sustain loop.`
- `DIRECTION` set the direction of the grain.

## EffectSampleRateReducer

EffectSampleRateReducer plugin is used to reduce sample rate on audio buffer.
**Values**:
- `SAMPLE_STEP` to set sample step reduction.

## EffectVolumeClipping

EffectVolumeClipping plugin is used to clipping and volume on audio buffer.
**Values**:
- `VOLUME` to set volume. Till 100, it is the volume percentage, after 100 it is the gain.
- `GAIN_CLIPPING` set the clipping level.
- `DRIVE` to set drive and compression.

## EffectVolumeDrive

EffectVolumeDrive plugin is used to apply gain and volume on audio buffer.
**Values**:
- `VOLUME` to set volume. Till 100, it is the volume percentage, after 100 it is the gain.
- `DRIVE` to set drive and compression.

## EffectVolumeMultiFx

EffectVolumeMultiFx plugin is used to apply gain and volume on audio buffer, as well to apply a selected effect.
**Values**:
- `VOLUME` to set volume.
- `GAIN` to set gain.
- `FX_TYPE` select the effect.
- `FX_AMOUNT` set the effect amount.

## Mixer

Mixer audio plugin is used to mix tracks together.

- `Mixer4` is a 4-track mixer.
- `Mixer8` is a 8-track mixer.
- `Mixer12` is a 12-track mixer.
And input tracks start at 1, then 2, 3, ....
**Value**:
- `TRACK_1` to set volume on track 1, min = 0.0, max = 100.
- `TRACK_2` to set volume on track 2.
- ...
- `MUTE_1` to mute track 1, `0.0` to unmute, `1.0` to mute.
- `MUTE_2` to mute track 2.
- ...
**Config**:
- `"trackStart": 7` to set track 7 as first track, then 8, 9, ...
 - `"divider": 0.5` to set a custom divider. By default, divider equals 1 divided by the number of tracks.

**Values**:
- `STEP_VELOCITY` set selected step velocity
- `STEP_START` set selected step sample start point
- `STEP_END` set selected step sample end point
- `STEP_ENABLED` toggle selected step
- `STEP_FILENAME` select sample file for selected step
- `SELECTED_STEP` select the step to edit
- `STATUS` set status: off, on, next. Default: off
    Play/Stop will answer to global event. However, you may want to the sequencer to not listen to those events or to only start to play on the next sequence iteration.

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
**Values**:
- `DETUNE` detuning all playing step notes by semitones
- `STATUS` set status: off, on, next. Default: off
    Play/Stop will answer to global event. However, you may want to the sequencer to not listen to those events or to only start to play on the next sequence iteration.
- `NOTE_REPEAT` set note repeat mode: 1/32 bar, 1/16 bar, 1/8 bar, 1/4 bar, 1/2 bar, 1 bar
**Config**:
- `"target": "pluginName"` the plugin to send notes to
- `"stepCount": 32` set the number of steps

## SerializeTrack

SerializeTrack plugin is used to serialize track on disk. It will scan all the plugins on the given track and save them on disk.
**Values:**
- `VARIATION` switch between different track serialization variations (clip).
**Config**:
- `"filename": "track"` to set filename. By default it is `track`.
- `"workspaceFolder": "workspaces"` to set workspace folder. By default it is `data/workspaces`.
- `"maxVariation": 12` to set max variation. By default it is `12`.
- `"saveBeforeChangingVariation": true` toggle to enable variation edit mode. If set to false variation will be read only. If set to true, every changes will be save before to switch to the next variation. Default is false`.

## SynthBass

Synth engine to generate bass sounds.
**Values**:
- `PITCH` set the pitch.
- `DURATION` set the duration of the envelop.
- `DECAY_LEVEL` set the decay level.
- `DECAY_TIME` set the decay time percentage base on the total duration.
- `CUTOFF` to set cutoff frequency of low pass filter.
- `RESONANCE` to set resonance.
- `GAIN_CLIPPING` set the clipping level.
- REVERB controls delay time, feedback, and mix with one parameter.
- FREQ_RATIO sets the frequency of the bass.
- `WAVEFORM_TYPE` Select waveform type (wavetable, sawtooth, square...).
- `SHAPE` Morhp over the waveform shape.
- `MACRO` Macro is arbitrary parameter depending of selected waveform type.
- `BOOST` to set compression or bass boost.

## SynthDrum23

Synth engine to generate drum sounds using wavetables.
**Values**:
- `WAVEFORM_TYPE` Select waveform type (wavetable, sine, triangle...).
- `SHAPE` Morhp over the waveform shape.
- `MACRO` Macro is arbitrary parameter depending of selected waveform type.
- `PITCH` Modulate the pitch.
- `DURATION` set the duration of the envelop.
- `GAIN_CLIPPING` set the clipping level.
- `HIGH_FREQ_BOOST` set the high boost level.
- `OSC2` second oscillator.
- `OSC2_FREQ` sets the base frequency of the percussive tone.
- `LAYER2_CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `LAYER2_RESONANCE` to set resonance.

## SynthDrumSample

SynthDrumSample is a very basic plugin to play one shot sample.
**Values**:
- `START` set the start position of the sample
- `END` set the end position of the sample
- `BROWSER` to browse between samples to play.
**Config**:
- `"samplesFolder": "samples"` set samples folder path.

## SynthFM2

Fm synth engine using 4 operators.

Work in progress
**Data ID**:
- `ALGO` return current algorithm

## SynthKick23

Synth engine to generate drum sounds using wavetables (copy of SynthDrum23 slighlty simpler but optimized).
**Values**:
- `WAVEFORM_TYPE` Select waveform type (wavetable, sine, triangle...).
- `SHAPE` Morhp over the waveform shape.
- `MACRO` Macro is arbitrary parameter depending of selected waveform type.
- `PITCH` Modulate the pitch.
- `DURATION` set the duration of the envelop.
- `AMP_MORPH` morph on the shape of the envelop of the amplitude.
- `CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `RESONANCE` to set resonance.
- `GAIN_CLIPPING` set the clipping level.
- `HIGH_FREQ_BOOST` set the high boost level.
- `OSC2` second oscillator.
- `OSC2_FREQ` sets the base frequency of the percussive tone.
- `LAYER2_CUTOFF` to set cutoff frequency and switch between low and high pass filter.
- `LAYER2_RESONANCE` to set resonance.
- `LAYER2_AMP_MORPH` morph on the shape of the envelop of the amplitude from the second layer.
- `LAYER2_DURATION` set the duration of the second layer.
- `DRIVE` to set distortion drive.
- `COMPRESS` to set distortion compression.
- `BASS` to set bass boost.
- `WAVESHAPE` to set waveshape.

## SynthMetalic

Synth engine to generate metalic sounds.
**Values**:
- `DURATION` controls the duration of the envelope.
- `BASE_FREQ` sets the base frequency of the percussive tone.
- `RESONATOR` controls the strength of the resonator.
- `TIMBRE` adjusts the tonal character by shaping the harmonic content.
- `BOOST` boost transient or add some distortion.
- `TONE_DECAY` adjusts the decay rate of the tonal component.
- REVERB controls delay time, feedback, and mix with one parameter.
- FM_FREQ sets the frequency of the modulator wave.
- FM_AMP controls the intensity of frequency modulation.
- ENV_MOD intensity of envelope modulation.
- ENV_SHAPE controls the shape of the envelope.

## SynthMonoSample

SynthMonoSample is a very basic plugin to play sample.
**Values**:
- `START` set the start position of the sample
- `END` set the end position of the sample
- `BROWSER` to browse between samples to play.
- `LOOP_POSITION` set the position of the sustain loop
- `LOOP_LENGTH` set the length of the sustain loop
- `LOOP_RELEASE` set a delay before the sustain loop ends when note off is triggered
**Config**:
- `"samplesFolder": "samples"` set samples folder path.
- `"showLoopSustainInUnit": false` show the calculated number of loop before to finish release (default: true)
**Data ID**:
- `SAMPLE_BUFFER` return a representation of the current sample loaded in buffer
- `SAMPLE_INDEX` return the current index of the playing sample

## SynthMulti

Synth engine to generate multiple kind of sounds.
**Values**:
- `ENGINE` select the drum engine.
- `ATTACK` controls the duration of the envelope.
- `RELEASE` controls the duration of the envelope.

## SynthMultiDrum

Synth engine to generate multiple kind of drum sounds.
**Values**:
- `ENGINE` select the drum engine.
- `DURATION` controls the duration of the envelope.
- `AMP_MORPH` morph on the shape of the envelop of the amplitude.

## SynthMultiSample

Multiple engines to play with samples.
**Values**:
- `ENGINE` select the drum engine.
**Values**:
- `START` set the start position of the sample
- `END` set the end position of the sample
- `BROWSER` to browse between samples to play.
- `LOOP_POSITION` set the position of the sustain loop
- `LOOP_LENGTH` set the length of the sustain loop
- `LOOP_RELEASE` set a delay before the sustain loop ends when note off is triggered
**Data ID**:
- `SAMPLE_BUFFER` return a representation of the current sample loaded in buffer
- `SAMPLE_INDEX` return the current index of the playing sample

## SynthSample

SynthSample is a multi voice sample player with a bunch of tweaking to transform a simple sample to something completely different...
**Values**:
- `START` set the start position of the sample
- `END` set the end position of the sample
- `LOOP_POSITION` set the position of the sustain loop
- `LOOP_LENGTH` set the length of the sustain loop
- `LOOP_RELEASE` set a delay before the sustain loop ends when note off is triggered
- `DENSITY` set the density of the voice. Density is adding more voice (sub voice) with a little delay on each added sub voice
- `DENSITY_DELAY` set the delay between each sub voice
- `DENSITY_RANDOMIZE` set the density randomize. If randomize is set, the density starting delay is random and while change on each sustain loop.
- `BROWSER` to browse between samples to play.
**Config**:
- `"sampleFolder": "samples"` set samples folder path.
- `"voiceAllowSameNote": false` toggle voice playing the same note. If true, same note can be played at the same time on different voices. Default is `true`.
- `"baseNote": 52` set the base note. The base note is used to determine how many semitone must be added compare to the original sample. Default is `60` (middle C).

## SynthWavetable

A simple synth engine that can generate a wide range of sounds but still quiet simple to use and cpu efficient.
**Values**:
- `PITCH` set the pitch.
- `ATTACK` set the attack time.
- `RELEASE` set the release time.
- `FREQUENCY_MOD` set the frequency modulation using the envelope output.
- `CUTOFF_MOD` set the cutoff modulation using the envelope output.
- `RESONANCE_MOD` set the resonance modulation using the envelope output.
- `FILTER_TYPE` Select filter type.
- `FILTER_CUTOFF` set the filter cutoff frequency.
- `FILTER_RESONANCE` set the filter resonance.
- `WAVE` select the wavetable.
- `WAVE_EDIT` morph the wavetable.
- `LFO_RATE` set the LFO rate.
- `LFO_WAVEFORM` set the LFO waveform.
- `LFO_FREQ_MOD` set the LFO depth for frequency modulation.
- `LFO_AMPLITUDE_MOD` set the LFO depth for amplitude modulation.
- `LFO_WAVE_MOD` set the LFO depth for wave modulation.
- `LFO_CUTOFF_MOD` set the LFO depth for cutoff modulation.
- `LFO_RESONANCE_MOD` set the LFO depth for resonance modulation.

## TapeRecording

TapeRecording plugin is used to record audio buffer for a given track.
**Values**:
- `TRACK` to set the track number.
**Config**:
- `"folder": "tape"` to set samples folder path.
- `"filename": "track"` to set filename. By default it is `track`.
- `"maxFileSize": 200` to set max file size. By default it is `200MB`.
- `"maxTrack": 32` to set the max track number. By default it is `32`.
**Data ID**:
- `PLAY_STOP` play or stop the recorded wavfile
- `SYNC` watch for file change and set play state
- `SAVE` save the recorded wavfile

## Tempo

Tempo audio module is responsible for clocking events. The main purpose is to send clock events to other plugins.
A good example is the sequencer.

> [!NOTE]
> - `TODO` select between internal vs midi clock
**Values**:
- `BPM` in beats per minute
**Config**:
- `"bpm": 120.0` to set default beat per minute
- `"clockTrack": 32` set the track for clock