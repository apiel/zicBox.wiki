
List of icon used in plugin component:


- `&icon::backspace`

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

## KeypadLayout

Some components might want to use a keypad layout.


- `KEYMAP: controllerName key action [param] [color]` Map an action to a controller key. Use `Keyboard` as `controllerName` to use computer keyboard. Any key of one character will be converted to scancode. Supported keys: a-z, A-Z, 0-9. For other special char, use scancode values with at least two digits (e.g. 4 should be written as 04).