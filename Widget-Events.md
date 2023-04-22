Widgets can subscribe to events using functions. The function will be called when the event is emitted.

To subscribe to add one of the following functions to your widget:

## Events:

### `event_click(x, y, button)`

Called when the user clicks the mouse on the widget.

### `event_defocus(x, y, button)`

Called when the user clicks the mouse on the screen outside the widgetd.

### `event_scroll(direction)`

Called when the user scrolls the mouse wheel while the mouse is over the widget.

### `event_char(char)`

Called when the user types a character on the keyboard.

### `event_key(key, keycode, holding)`

Called when a key is pressed.

### `event_paste(text)`

Called when the user pastes text into the widget.
