


## ScrollGroup

ScrollGroup is a container that scroll the grouped component together.


- `CONTAINER_BACKGROUND_COLOR: color` is the background color of the component.

- `SCROLL_TO_CENTER: true/false` scroll to center (default: false).

- `SCROLL_OFFSET: 100` set the where group component start to scroll. By default 70% from container height.

## Visibility

Visibility is a container that show/hide the components for a given group index.


- `CONTAINER_BACKGROUND_COLOR: color` is the background color of the component.

- `VISIBILITY_GROUP: 0` the group index to show/hide the components.

- `VISIBILITY_CONTEXT: index SHOW_WHEN/SHOW_WHEN_NOT/SHOW_WHEN_OVER/SHOW_WHEN_UNDER value` the context index to show/hide the components for a given value.



## Icons

List of icon used in plugin component:


- `&icon::backspace`

- `&icon::backspace::filled`

- `&icon::play`

- `&icon::play::filled`

- `&icon::stop`

- `&icon::stop::filled`

- `&icon::pause`

- `&icon::pause::filled`

- `&icon::arrowUp`

- `&icon::arrowUp::filled`

- `&icon::arrowDown`

- `&icon::arrowDown::filled`

- `&icon::arrowLeft`

- `&icon::arrowLeft::filled`

- `&icon::arrowRight`

- `&icon::arrowRight::filled`

- `&icon::musicNote`

- `&icon::musicNote::pixelated`

- `&icon::toggle`

- `&icon::toggle::rect`

- `&icon::trash`

- `&empty`

## KeypadLayout

Some components might want to use a keypad layout.


- `KEYMAP: controllerName key action [param] [color]` Map an action to a controller key. Use `Keyboard` as `controllerName` to use computer keyboard. Use 'A' to 'Z' and '0' to '9' to use computer keyboard. Other key should use scancode number without quotes.


SDL Components

ZicBox load UI plugin, called component, and organize them by views. Those components have access to each others and to the audio plugins.


## SDL ButtonBar

Button bar components dynamically give label to some push buttons.

> [!NOTE] WIP WIP work in progress...


**Keyboard actions**:

- `item` to select item.

- `BACKGROUND: #333333` set the background color and activate background drawing.

- `FONT_COLOR: #ffffff` set the font color.

- `FONT_SIZE: 10` set the font size.

## SDL Button

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Button.png" />

Push button component that trigger an action when pressed and released.


**Keyboard actions**:

- `trigger` is used to trigger the button.

**Config**:

- `ON_PRESS: action` is used to set an action when the button is pressed, e.g: `ON_PRESS: &SET_VIEW name`.

- `ON_RELEASE: action` is used to set an action when the button is released, e.g: `ON_RELEASE: &SET_VIEW name`.

- `ON_LONG_PRESS: action` is used to set an action when the button is long pressed.

- `ON_LONG_PRESS_RELEASE: action` is used to set an action when the button is released when long pressed.

- `LABEL: label` is used to set the text of the button. [Icons](https://github.com/apiel/zicBox/wiki/04-UI-Component-plugins#icons) can also be used, e.g.: `LABEL: &icon::play::filled`.

- `COLOR: color` is used to set the color of the button.

- `ICON_COLOR: color` is used to set the color of the button icon.

- `BACKGROUND_COLOR: color` is used to set the background color of the button.

- `PRESSED_BACKGROUND_COLOR: color` is used to set the background color of the button when pressed.

- `FONT_SIZE: size` is used to set the font size of the button. Font size is also used to defined the height of the icon.

**Actions**:

- `ON_PRESS: &SET_VIEW name` sets the specified view when the button is pressed.

- `ON_PRESS: &NOTE_ON pluginName note velocity` send the note on the specified plugin when the button is pressed.

- `ON_PRESS: &NOTE_OFF pluginName note` send the note off the specified plugin when the button is pressed.

- `ON_PRESS: &DATA pluginName dataId` send the data to the specified plugin when the button is pressed.

- `ON_PRESS: &SHIFT true/false` set shift value.

- `ON_PRESS: &AUDIO_EVENT id` send audio event when the button is pressed.

- `STOP` to send stop event to all tracks

- `START` to send start event to all tracks

- `PAUSE` to send pause event to all tracks

- `TOGGLE_PLAY_PAUSE` to send toggle play pause event to all tracks

- `ON_PRESS: pluginName key value` sets the value of the specified plugin key when the button is pressed.

## SDL Encoder2

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Encoder2.png" />

Encoder2 is used to display current audio plugin value for a given parameter.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

- `TYPE: TWO_SIDED` is used to set the encoder type
    - `TYPE: TWO_SIDED` when there is a centered value like PAN and you want to show both side value: 20%|80%


- `LABEL: custom_label` overwrite the value label

- `COLOR: #3791a1` set the ring color

- `BACKGROUND_COLOR: #000000` set the background color

- `TEXT_COLOR: #ffffff` set the text color

- `KNOB_COLOR: #888888` set the knob color (middle circle)

- `FLOAT_PRECISION: 2` set how many digits after the decimal point (by default none)

- `SHOW_KNOB: FALSE` show the knob (middle circle) (default TRUE)

- `SHOW_GROUP: TRUE` show group if the component is part of the current active group (default FALSE)

- `SHOW_VALUE: TRUE` show value (default TRUE)

- `SHOW_UNIT: TRUE` show unit (default TRUE)

- `FONT_UNIT_SIZE: 12` set the unit font size

- `FONT_VALUE_SIZE: 12` set the value font size

- `KNOB_CENTERED: TRUE`

- `STRING_VALUE_REPLACE_TITLE: true` instead to show string value in knob, show under the knob. Can be useful for long string value.

## SDL EncoderBar2

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/EncoderBar2.png" />

EncoderBar2 is used to display current audio plugin value for a given parameter.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

- `TYPE: TWO_SIDED` is used to set the encoder type
    - `TYPE: TWO_SIDED` when there is a centered value like PAN and you want to show both side value: 20%|80%


- `LABEL: custom_label` overwrite the value label

- `BACKGROUND: #000000` set the background color

- `COLOR: #555555` set the background progress bar color. To be set after BACKGROUND parameter, else it will be overwritten.

- `TEXT_COLOR: #ffffff` set the text color

- `FLOAT_PRECISION: 2` set how many digits after the decimal point (by default none)

- `SHOW_VALUE: TRUE` show value (default TRUE)

- `SHOW_UNIT: TRUE` show unit (default TRUE)

- `FONT_UNIT_SIZE: 12` set the unit font size

- `FONT_VALUE_SIZE: 12` set the value font size

## SDL EncoderBar

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/EncoderBar.png" />

EncoderBar is used to display current audio plugin value for a given parameter.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

- `TYPE: TWO_SIDED` is used to set the encoder type
    - `TYPE: TWO_SIDED` when there is a centered value like PAN and you want to show both side value: 20%|80%


- `LABEL: custom_label` overwrite the value label

- `BACKGROUND: #000000` set the background color

- `COLOR: #555555` set the background progress bar color. To be set after BACKGROUND parameter, else it will be overwritten.

- `TEXT_COLOR: #ffffff` set the text color

- `FLOAT_PRECISION: 2` set how many digits after the decimal point (by default none)

- `SHOW_VALUE: TRUE` show value (default TRUE)

- `SHOW_UNIT: TRUE` show unit (default TRUE)

- `FONT_UNIT_SIZE: 12` set the unit font size

- `FONT_VALUE_SIZE: 12` set the value font size

## SDL FmAlgo

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo1.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo2.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo3.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo4.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo5.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo6.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo7.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo8.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo9.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo10.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo11.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo12.png" />

Show FM algorithm and change them. The filled square are the carrier where audio is outputted and the not filled square are the operators modulating the frequency.


- `COLOR: #FFFFFF` set the text color.

- `BACKGROUND_COLOR: #333333` set the background color.

- `VALUE: pluginName keyName` is used to set the value to control.

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component.

- `DATA_ID: 0` is used to set the data id that will return the current algorithm layout.

## SDL GridMini

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/GridMini.png" />

Can handle sequencer per track.
The component is expecting:
- to have a sequencer audio plugin called `Sequencer` on 8 tracks.
- to have volume audio plugin called `Volume` on each track.


**Keyboard actions**:

- `key10` is used to assign one of the 10 keys for the 10 buttons control of GridMini.

**Configs**:

- `FIRST_COLUMN_WIDTH: width` to specify the width of the first column (track column)

- `ITEM: track_id name param_view page_count [step_view]` to change the name of a track `ITEM: 1 Synth synth_1 4`.

- `MASTER_PAGE_COUNT: count` to specify the number of master pages.

## SDL GridSequencer

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/GridSequencer.png" />

Can handle sequencer per track.
The component is expecting:
- to have a sequencer audio plugin called `Sequencer` on 12 tracks.
- to have volume audio plugin called `Volume` on each track.

> [!NOTE]
> - `TODO` make volume plugin configurable and possibility to use mixer instead of single volume effect
> - `TODO` switch clip/variation
> - `TODO` keypad action to toggle page views. E.g.: track view might have more parameter than the one visible on a single views. We need a way to be able to toggle between parameter views.
> - `TODO` make sequencer plugin name configurable
> - `TODO` make track configurable
> - `TODO` touch could be used to move up/down/left/right
> - `TODO` save single track clip under a given name
> - `TODO` load a specific track clip
> - `TODO` when sequencer status is `next`, track should blink


**Configs**:

- `FIRST_COLUMN_WIDTH: width` to specify the width of the first column (track column)

- `KEYPAD_LAYOUT: layout` inititates a keypad layout

-- Keyboard actions:

-- `track` to select track number: `KEYMAP: Keypad 1 track 2` will select track 2 when key 1 is pressed.

-- `param` to select parameter number: `KEYMAP: Keypad 1 param 2 20` will select parameter 2 when key 1 is pressed. Color must be specified, in this example color is 20.

-- `row` to select row number: `KEYMAP: Keypad 1 row -1` will decrement the current row selection when key 1 is pressed.

-- `col` to select column number: `KEYMAP: Keypad 1 col -1` will decrement the current column selection when key 1 is pressed.

-- `master` to select master track: `KEYMAP: Keypad 1 master` will select master when key 1 is pressed.

-- `variation` to select variation: `KEYMAP: Keypad 1 variation` will select variation when key 1 is pressed.

-- `step` to update a step: `KEYMAP: Keypad 1 step 4` will update step 4 when key 1 is pressed.

-- `layout` to select a layout: `KEYMAP: Keypad 1 layout 2` will select layout 2 when key 1 is pressed. The numeric id of the layout corresponds to the order of initialization.

-- `none` to disable keypad button: `KEYMAP: Keypad 1 none` will disable the button 1.

- `SELECTED_LAYOUT: name` to change the selected keypad layout. By default the last initiated keypad layout is selected.

- `TRACK_PAGE_COUNT: track_id count` to specify the number of track pages. By default it is 2.`

- `TRACK_NAME: track_id name` to change the name of a track.`

- `TRACK_VIEW: track_id name` to set the view name of a track. By default it is `TrackParams_track_1`, `TrackParams_track_2`, ...

- `STEP_VIEW: track_id name` to set the view name of step editing. By default it is `StepParams_track_1`, `StepParams_track_2`, ...

- `MASTER_PAGE_COUNT: count` to specify the number of master pages.

## SDL KeyInfoBar

KeyInfoBar components provide some information about the current kaypad layout.


**Keyboard actions**:

- `item` to select item.

- `BACKGROUND: #333333` set the background color and activate background drawing.

- `FONT_COLOR: #ffffff` set the font color.

- `FONT_SIZE: 10` set the font size.

- `ICON_FIX: 1` remove 1 pixel to icon size, `ICON_FIX: 2` remove 2 pixel...

- `ICON_MARGIN_TOP: 1` set the icon top margin.

- `COLUMNS: 5` set the number of columns.

- `ITEM: name` add new item to list.

- `CHILD: name` add child to last item.

## SDL Monitoring

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Monitoring.png" />

Monitoring component show the current CPU usage.


- `COLOR: #999999` set component color

## SDL NavBar

Navigation bar components draw a scrollable menu to be used with buttons/keys.

> [!NOTE] WIP WIP work in progress...


**Keyboard actions**:

- `next` to navigate to the next items.

- `prev` to navigate to the previous items.

- `btnLeft` to select left item.

- `btnMiddle` to select middle item.

- `btnRight` to select right item.

- `BACKGROUND: #333333` set the background color and activate background drawing.

- `FONT_COLOR: #ffffff` set the font color.

- `FONT_SIZE: 10` set the font size.

- `ARROW_WIDTH: 10` set the arrow size.

- `ITEM: view label` add an item.

## SDL Pad

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Pad.png" />

XY pad component, allows to control two audio plugin value parameters.


`VALUE_X: pluginName key` set X value to update on audio plugin parameter

`VALUE_Y: pluginName key` set Y value to update on audio plugin parameter

`HOLD_VALUE: true|false` set if the value should be held or not

`RELEASE_X: value` X value set when pad is released

`RELEASE_Y: value` Y value set when pad is released

`COLOR: color` set the color of the pad

## SDL Play

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Play.png" />

Play component toggle play and pause, or stop on long press.


- `BACKGROUND_COLOR: #000000` set background color

- `TEXT_COLOR: #FFFFFF` set text color

- `ICON_COLOR: #AAAAAA` set value color

## SDL RectComponent

Draw a rectangle on the view. Can be use to group elements together.


- `BACKGROUND: #333333` set the background color and activate background drawing.

- `BORDER: #333333` set the border color and activate border drawing.

- `RADIUS: 15` set the radius of the rounded corners.

## SDL Sample

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Sample.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Sample2.png" />

Sample is used to display an audio sample, sustain position, and start/end position.
The little green dot are the current playing positions of the sample.

[SampleComponent.webm](https://github.com/apiel/zicBox/assets/5873198/a31fe431-58dc-4379-bfd1-a752d2ea579d)


**Keyboard actions**:

- `play` is used to play the sample. `KEYMAP: Keyboard 44 play 60` will trigger note on 60 when pressing space on keyboard.

- `COLOR: #FFFFFF` set color of the waveform

- `BACKGROUND_COLOR: #000000` set background color

- `KEYS: BROWSER START END SUSTAIN LENGTH` set the key parameter to use from plugin

- `AUDIO_PLUGIN: pluginName bufferDataId` set the plugin to use from plugin

## SDL SequencerBar

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/SequencerBar.png" />

Make minimal representation of the sequencer.


- `COLOR: #999999` set component color

## SDL TextComponent

Draw a text on the view.


- `TEXT: Hello World` set the text.

- `COLOR: #FFFFFF` set the text color. Default is white.

- `FONT_SIZE: 10` set the font size. Default is 12.

- `ALIGN: left` set the text align. Default is center.

- `BOLD: true` set bold text.

## SDL Toggle

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Toggle.png" />

Toggle an audio plugin value parameter between his minimum and maximum value.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component. Rotating left will turn of the toggle, rotating right will turn it on.

- `LABEL: custom_label` overwrite the value label

- `OFF_LABEL: custom_off_label` overwrite the label when status is off

- `BACKGROUND_COLOR: #000000` set the background color

- `TEXT_COLOR: #ffffff` set the text color

- `TOGGLE_COLOR: #888888` set the toggle button color

- `SHOW_GROUP: TRUE` show group if the component is part of the current active group (default FALSE)

**Data**:

## SDL WaveComponent

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/Wave.png" />

WaveComponent will display the represention of a waveform and associated modulation envelope.


**Keyboard actions**:

- `play` is used to play the sample. `KEYMAP: Keyboard 44 play 60` will trigger note on 60 when pressing space on keyboard.

- `COLOR: #FFFFFF` set color of the waveform

- `BACKGROUND_COLOR: #000000` set background color

- `ENVELOP_DATA_ID: id` is the id of the envelope data.

- `PLUGIN: plugin_name` set plugin target

- `NAME: key` set key to get name from wave




Pixel Components

ZicBox load UI plugin, called component, and organize them by views. Those components have access to each others and to the audio plugins.


## GraphComponent

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/adsr.png" />

Show a representation of the ADSR envdelop.


**Config**:

- `PLUGIN: plugin_name` set plugin target

- `OUTLINE: true/false` is if the envelop should be outlined (default: true).

- `FILLED: true/false` is if the envelop should be filled (default: true).

- `BACKGROUND_COLOR: color` is the background color of the component.

- `FILL_COLOR: color` is the color of the envelop.

- `OUTLINE_COLOR: color` is the color of the envelop outline.

- `TEXT_COLOR1: color` is the color of the value.

- `TEXT_COLOR2: color` is the color of the unit.

- `INACTIVE_COLOR_RATIO: 0.0 - 1.0` is the ratio of darkness for the inactive color (default: 0.5).

- `ENCODERS: A_encoder_id D_encoder_id S_encoder_id R_encoder_id` is the id of the encoder to update given value.

- `VALUES: A_value D_value S_value R_value` are the values id for the encoders and data point.

## Clips

Clips components to draw a rectangle.


**Config**:

- `BACKGROUND_COLOR: color` is the background color of the component.

- `FOREGROUND_COLOR: color` is the foreground color of the component.

- `TEXT_COLOR: color` is the text color of the component.

- `COLOR: color` is the foreground color of the component.

- `PLUGIN: plugin_name` set plugin target for serializer

- `SEQ_PLUGIN: plugin_name` set plugin target for sequencer.

## Drum envelop

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/DrumEnvelop.png" />

Show a representation of a drum envelop (envelop with relative time and modulation, without sustain).


**Config**:

- `PLUGIN: plugin_name` set plugin target

- `ENVELOP_DATA_ID: id` is the id of the envelope data.

- `STEP_DATA_ID: id` is the data id to get/set the current step/phase to edit.

- `TIME_DATA_ID: id` is the data id to get/set the step to time.

- `MOD_DATA_ID: id` is the data id to get/set the step to mod.

- `OUTLINE: true/false` is if the envelop should be outlined (default: true).

- `FILLED: true/false` is if the envelop should be filled (default: true).

- `ENCODER_PHASE: id` is the id of the encoder to control the phase.

- `ENCODER_TIME: id` is the id of the encoder to control the time.

- `RENDER_TITLE_ON_TOP: true/false` is if the title should be rendered on top (default: true).

- `ENCODER_MODULATION: id` is the id of the encoder to control the modulation.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `FILL_COLOR: color` is the color of the envelop.

- `OUTLINE_COLOR: color` is the color of the envelop outline.

- `TEXT_COLOR: color` is the color of the text.

- `CURSOR_COLOR: color` is the color of the cursor.

- `INACTIVE_COLOR_RATIO: 0.0 - 1.0` is the ratio of darkness for the inactive color (default: 0.5).

## Encoder3

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/Encoder3.png" />

Encoder3 is used to display current audio plugin value for a given parameter.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

- `TYPE: TWO_SIDED` is used to set the encoder type
    - `TYPE: TWO_SIDED` when there is a centered value like PAN and you want to show both side value: 20%|80%


- `LABEL: custom_label` overwrite the value label

- `COLOR: #3791a1` set the ring color

- `BACKGROUND_COLOR: #000000` set the background color

- `TEXT_COLOR: #ffffff` set the text color

- `FLOAT_PRECISION: 2` set how many digits after the decimal point (by default none)

- `USE_SECOND_COLOR: value` set the percentage value when `BAR2_COLOR` should be used instead of `BAR_COLOR`, e.g. 0.5 will switch at 50%

- `SHOW_GROUP: TRUE` show group if the component is part of the current active group (default FALSE)

- `SHOW_VALUE: TRUE` show value (default TRUE)

- `SHOW_UNIT: TRUE` show unit (default TRUE)

- `FONT_UNIT_SIZE: 12` set the unit font size

- `FONT_VALUE_SIZE: 12` set the value font size

- `FONT_TITLE_SIZE: 12` set the title font size

- `STRING_VALUE_REPLACE_TITLE: true` instead to show string value in knob, show under the knob. Can be useful for long string value.

## FmAlgo

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo1.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo2.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo3.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo4.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo5.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo6.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo7.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo8.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo9.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo10.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo11.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/SDL/fm/algo12.png" />

Show FM algorithm and change them. The filled square are the carrier where audio is outputted and the not filled square are the operators modulating the frequency.


- `BACKGROUND_COLOR: #333333` set the background color.

- `VALUE: pluginName keyName` is used to set the value to control.

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component.

- `DATA_ID: 0` is used to set the data id that will return the current algorithm layout.

- `TEXT_COLOR: #FFFFFF` set the text color.

- `BORDER_COLOR: #888888` set the border color.

## GraphEncoderComponent

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/graphEncoder.png" />

Show a representation of data points and provide a way to control them.


**Config**:

- `PLUGIN: plugin_name` set plugin target

- `OUTLINE: true/false` is if the envelop should be outlined (default: true).

- `FILLED: true/false` is if the envelop should be filled (default: true).

- `BACKGROUND_COLOR: color` is the background color of the component.

- `FILL_COLOR: color` is the color of the envelop.

- `OUTLINE_COLOR: color` is the color of the envelop outline.

- `TEXT_COLOR1: color` is the color of the value.

- `TEXT_COLOR2: color` is the color of the unit.

- `INACTIVE_COLOR_RATIO: 0.0 - 1.0` is the ratio of darkness for the inactive color (default: 0.5).

- `DATA_ID: data_id` is the data id to get the shape/graph to draw.

- `ENCODER: encoder_id value [string]` is the id of the encoder to update given value, e.g. `ENCODER: 0 LEVEL`. Set `string` to force using string rendering.

## HiddenValue

Hidden value component is used to change a value without showing it.


- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

## Keyboard

Keyboard components to display keyboard.


**Config**:

- `REDIRECT_VIEW: viewName` is the view to return when the edit is finished.

- `DONE_DATA: plugin data_id` is the data id to return when the edit is done.

- `BACKGROUND_COLOR: color` is the color of the background.

- `TEXT_COLOR: color` is the color of the text.

- `SELECTION_COLOR: color` is the color of the selection.

- `ITEM_BACKGROUND: color` is the color of the item background.

## List

List components to display list of items.


**Config**:

- `REDIRECT_VIEW: viewName` is the view to return when the edit is finished.

- `ADD_ITEM: text` is the item to add to the list.

- `PLUGIN: plugin` is the plugin to use to make action on the list.

- `BACKGROUND_COLOR: color` is the color of the background.

- `TEXT_COLOR: color` is the color of the text.

- `SELECTION_COLOR: color` is the color of the selection.

- `ITEM_BACKGROUND: color` is the color of the item background.

## Rect

Rect components to draw a rectangle.


**Config**:

- `COLOR: color` is the color of the component.

- `FILLED: true/false` is if the rectangle should be filled (default: true).

## Sample

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/pixel/Sample.png" />

Sample is used to display an audio sample, sustain position, and start/end position.
The little green dot are the current playing positions of the sample.


- `BACKGROUND_COLOR: #000000` set background color

- `OVERLAY_COLOR:#a2beb8` set overlay color

- `OVERLAY_EDGE_COLOR:#a6b1ab` set overlay edge color

- `LOOP_START_COLOR:#548ebe` set loop start point color

- `LOOP_END_COLOR:#548ebe` set loop end point color

- `LOOP_POINTS_COLOR:#548ebe` set loop end and start point color

- `KEYS: BROWSER START END SUSTAIN LENGTH` set the key parameter to use from plugin

- `PLUGIN: pluginName bufferDataId [sampleIndexDataId]` set the plugin to use from plugin

## SeqBar

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/seqBar.png" />


**Config**:

- `SEQ_PLUGIN: plugin_name [get_steps_data_id]` set plugin target for sequencer

- `NAME_PLUGIN: plugin_name value_key` set the plugin target to be used for the name.

- `NAME: name` set the name of the component.

- `VOLUME_PLUGIN: plugin_name value_key` is used for the volume bar (but can be any else).

- `SELECT_ITEM_CONTEXT: context_id` is the context id for the selected item (default is 10).

- `BACKGROUND_COLOR: color` is the background color of the component.

- `TEXT_COLOR: color` is the color of the text.

- `FOREGROUND_COLOR: color` is the foreground color.

- `ACTIVE_STEP_COLOR: color` is the color of the active step.

- `NAME_COLOR: color` is the color of the name.

- `SELECTION_COLOR: color` is the selection color.

## SeqProgressBarComponent

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/seqProgressBar.png" />


**Config**:

- `SEQ_PLUGIN: plugin_name [get_steps_data_id]` set plugin target for sequencer

- `VOLUME_PLUGIN: plugin_name value_key` is used for the volume bar (but can be any else).

- `BACKGROUND_COLOR: color` is the background color of the component.

- `FOREGROUND_COLOR: color` is the foreground color.

- `ACTIVE_COLOR: color` is the color of the active step.

- `SELECTION_COLOR: color` is the selection color.

## SeqSynthBar

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/seqSynthBar.png" />


**Config**:

- `SEQ_PLUGIN: plugin_name [get_steps_data_id]` set plugin target for sequencer

- `NAME_PLUGIN: plugin_name value_key` set the plugin target to be used for the name.

- `NAME: name` set the name of the component.

- `VOLUME_PLUGIN: plugin_name value_key` is used for the volume bar (but can be any else).

- `SELECT_MENU_CONTEXT: context_id` is the context id for the selected synth menu (default is 11).

- `SELECT_ITEM_CONTEXT: context_id` is the context id for the selected item (default is 10).

- `ITEMS: name name name name name` is the name of the items.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `TEXT_COLOR: color` is the color of the text.

- `FOREGROUND_COLOR: color` is the foreground color.

- `ACTIVE_STEP_COLOR: color` is the color of the active step.

- `NAME_COLOR: color` is the color of the name.

- `SELECTION_COLOR: color` is the selection color.

## Spectrogram

Spectrogram components to display audio spectrogram.


**Config**:

- `BACKGROUND_COLOR: color` is the background color of the component.

- `WAVE_COLOR_OUT: color` is the color of the wave.

- `WAVE_COLOR_MIDDLE: color` is the color of the wave.

- `WAVE_COLOR_IN: color` is the color of the wave.

- `TEXT_COLOR: color` is the color of the text.

- `TEXT: text` is the text to display.

- `MIRROR: false` mirror the waveform horizontally (default: true).

## StepEdit

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/stepEdit.png" />

StepEdit component is used to edit a step value.


**Config**:

- `GROUP_RANGE: index1 index2` is the index of the first and last group for selection.

- `DATA: plugin_name data_id step_index` set plugin target

- `COUNTER_DATA_ID: data_id` is the data id to show active step.

- `SEQUENCE_DATA_ID: data_id` is the data id to show if the sequence is playing.

- `ENCODERS: encoder_id1 encoder_id2 encoder_id3` is the id of the encoder to update step value. This component use 3 encoders. In standard view, it will change note, velocity and length. In shift view, it will change note, condition and motion.

- `SHIFT_MODE: 255` set the index of the context variable bank to use to switch between velocity/length and condition/motion. There is 255 context variable banks share within the whole app.

- `GLOBAL_SHIFT: 0` set the index of the context variable bank to detect gloabl shift value.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `TEXT_COLOR: color` is the color of the text.

- `BAR_COLOR: color` is the color of the velocity bar.

- `BAR_BACKGROUND_COLOR: color` is the color of the velocity bar background.

- `TEXT_MOTION1_COLOR: color` is the first color of the motion text.

- `TEXT_MOTION2_COLOR: color` is the second color of the motion text.

## Text

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/text.png" />

Text component is used to display text.


**Config**:

- `TEXT: text` is the text of the component.

- `CENTERED: true/false` is if the text should be centered (default: false).

- `FONT_SIZE: size` is the font size of the component.

- `FONT: font` is the font of the component.

- `FONT_HEIGHT: height` is the font height of the component.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `COLOR: color` is the color of the component.

## TextGrid

TextGrid components to display text in a table.


**Config**:

- `ROW: text text text text text` is the text to add in row.

- `VISIBILITY_CONTEXT: index SHOW_WHEN/SHOW_WHEN_NOT/SHOW_WHEN_OVER/SHOW_WHEN_UNDER value` the context index to show/hide the components for a given value.

- `VISIBILITY_GROUP: SHOW_WHEN/SHOW_WHEN_NOT/SHOW_WHEN_OVER/SHOW_WHEN_UNDER group_id` the group index to show/hide the components.

- `BACKGROUND_COLOR: color` is the color of the background.

- `TEXT_COLOR: color` is the color of the text.

- `TEXT_COLOR2: color` is the color of the text.

- `ITEM_BACKGROUND: color` is the color of the item background.

## Value

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/value.png" />
<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/Pixel/value2.png" />

Value component is used to display an audio plugin value.


**Config**:

- `VALUE: pluginName keyName` is used to set the value to control

- `ENCODER_ID: 0` is used to set the encoder id that will interract with this component

- `FLOAT_PRECISION: 2` set how many digits after the decimal point (by default none)

- `USE_STRING_VALUE: true` use the string value instead of the floating point one (default: false)

- `BAR_HEIGHT: 2` set the bar height (default: 2)

- `BAR_BG_HEIGHT: 1` set the bar background height (default: 1)

- `VERTICAL_ALIGN_CENTER: true` set the text vertical alignment to center (default: false)

- `SHOW_VALUE: true` shows the value (default: true)

- `SHOW_UNIT: true` shows the unit (default: true)

- `SHOW_LABEL: true` shows the label (default: true)

- `SHOW_LABEL_OVER_VALUE: 4` shows the label over the value, 4 px from the top of the component (default: -1) `

- `LABEL_OVER_VALUE_X: 0` set the distance from the left of the component where the label will be placed. If -1 it is centered (default: -1)

- `LABEL: label` is the label of the component.

- `VALUE_FONT_SIZE: size` is the font size of the component.

- `LABEL_FONT_SIZE: size` is the font size of the component.

- `UNIT_FONT_SIZE: size` is the font size of the component.

- `FONT: font` is the font of the component.

- `VALUE_FONT_HEIGHT: 16` is the font height of the value.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `VALUE_COLOR: color` is the color of the value.

- `BAR_COLOR: color` is the color of the bar.

- `UNIT_COLOR: color` is the color of the unit.

- `LABEL_COLOR: color` is the color of the label.

## Workspaces

Workspaces components show the list of available workspaces.


**Config**:

- `PLUGIN: plugin` is the plugin to use to make action on the list.

- `WORKSPACE_FOLDER: workspaceFolder` to set workspace folder. By default it is `workspaces`.

- `BADGE_COLOR: badgeColor` to set badge color. By default it is `#23a123`.

- `ERROR_COLOR: errorColor` to set error color. By default it is `#ad6363`.