
ZicBox load UI plugin, called component, and organize them by views. Those components have access to each others and to the audio plugins.


## Drum envelop

Show a representation of a drum envelop (envelop with relative time and modulation, without sustain).


**Config**:

- `PLUGIN: plugin_name` set plugin target

- `ENVELOP_DATA_ID: id` is the id of the envelope data.

- `STEP_DATA_ID: id` is the data id to get/set the current step/phase to edit.

- `TIME_DATA_ID: id` is the data id to get/set the step to time.

- `MOD_DATA_ID: id` is the data id to get/set the step to mod.

- `BACKGROUND_COLOR: color` is the background color of the component.

- `ENVELOP_COLOR: color` is the color of the envelop.

- `TEXT_COLOR: color` is the color of the text.

- `CURSOR_COLOR: color` is the color of the cursor.

## Encoder2

<img src="https://raw.githubusercontent.com/apiel/zicBox/main/plugins/components/pixel/Encoder2.png" />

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

## KeyInfoBar

KeyInfoBar components provide some information about the current kaypad layout.


**Config**:

- `TEXT_COLOR: color` is the color of the text.