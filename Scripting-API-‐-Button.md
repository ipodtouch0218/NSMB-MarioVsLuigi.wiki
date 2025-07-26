## Button struct

Represents the current state of an [`Input`](https://github.com/ipodtouch0218/NSMB-MarioVsLuigi/wiki/Scripting-API-%E2%80%90-Input) button. Has members for detecting the rising/falling edges of the button press.

## Members

| Member | Description | Access |
|--------|-------------|--------|
| `isDown` | Whether or not the button is currently held down. | Read only |
| `wasPressed` | Whether or not the button was pressed on this frame. | Read only |
| `wasReleased` | Whether or not the button was released on this frame. | Read only |