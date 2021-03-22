A complete developers reference to the internal functions of InputCandy.  These functions are invoked within the master global.INPUTCANDY interface class, or are used in lists or for defining things like actions and bindings.

## Special values

- ``none`` maps to _noone_ and indicates "null" or "nothing" or "unset value"

## Basic Classes

### ICDevice

Created with:  __IC.New_ICDevice()

This class is used to build the gamepad device table of __INPUTCANDY.devices

| Property | Default | Description |
|----------|---------|-------------|
| index    | none    | The index of the device in the device list.  Usually an integer.  A value of none indicates this device is not in the master list of connected devices |
| type | ICDeviceType_nothing | The value of the #macro/enum ICDeviceType, that indicates if the device is a gamepad, keyboard/mouse or otherwise. |
| slot_id | none | The slot ID that can be used to pass to GML's built-in gamepad functions.  The slot ID is the address of the gamepad. |
| hat_count | 0 | A value for ICDeviceType_gamepad that indicates the number of "directional hats" present on the gamepad or flight stick |
| button_count | 0 | A value for gamepads that indicates the total number of buttons, usually inclusive of the start and select or menu and back buttons, not just activity buttons like ABXY. |
| button_thresholds | empty array | An array of thresholds, usually all the same value.  Only one button threshold is assigned to each device, even though this array attempts to map the thresholds to the number of buttons indicated by button_count.  This feature in previous versions of GameMaker supported multiple thresholds, and some devices may as well, but in GMS2 you can only set a master threshold for the button.  Generally a value of 0.5, this is the amount a person has to push down on a button for it to register as a press. |
| axis_count | 0 |  A value for gamepads that indicates the total number of "analog axis" - it takes two axis to create a "thumbstick", but this axis may indicate something else entirely.  For example, on the Atari VCS Classic Controller (joystick), it indicates the amount of "Twist" rotation.  Usually the first two axis are the left thumbstick of an XInput style Xbox controller, or a PS2/3/4 USB DirectInput controller.  These have a special name in GameMaker as "lh_axis" "lv_axis" (or left vertical/horizontal axis, making up the left thumbstick) and there is also the "rh_axis" and "rv_axis" that are supposed to indicate a "right thumbstick", but this may not always be the case.  Since these values have special meaning, they are assigned to a special property in a given ICDeviceState class (see below). |
| axis_deadzones | empty array | Similar the button_thresholds array, there is one element in the array for each axis present in axis_count.  However, there is actually only one master threshold that effects all of the settings.  In most cases, you will want a 0.1 value at minimum to help avoid the axis from indicating a position when the thumbstick isn't being touched.  It basically means "ignore values below this number" on a given analog axis. |
| guid | "none" | The GUID is a special string that contains device and manufacturer information, similar to a model number, but not quite.  Used in identifying specific gamepads and their features to some degree of accuracy, and is used with SDL to work with the Game Controller Database. |
| desc | "" | A name, usually read from the manufacturer's settings on the device |
| sdl | object | Contains SDL informational object from the Game Controller Database.  If the index of this object is -1, then it is unset.  ie if sdl.index == -1 then no value present |
| SDL_Mapping | "None" | An indicator that a special SDL Remapping String has been deployed on this device.  A value of "None" means that no remapping is present. (Usually the case.) |

### ICButtonState

Created with: __IC.New_ICButtonState()

This class is used to contain the instantaneous signal reading of a specific button, key or gamepad hat.

This method is applied to the following locations:  __INPUTCANDY.keys, __INPUTCANDY.mouseStates, and individual ICDeviceStates

| Property | Default | Description |
|----------|---------|-------------|
| button   | IC_none | Refers to the master index of signal values |
| signal_index | none | Usually the same as the button value, but indicates where exactly in the ``__INPUTCANDY.signals[]`` array |
| is_held | false | A boolean value indicating if the state of this signal is "currently depressed" |
| was_held | false | A boolean value indicating if the state of this signal is "not currently depressed but was depressed in the last frame" |
| held_for | 0 | A number indicating the number of frames this signal has remained in the is_held state. |

|Method|Description|
|------|-----------|
| __IC.ICButtonStatePrintDiagnostics(thisclass) | Returns a string containing the values of ICButtonState passed to it in human readable form for debugging purposes. |

### ICDeviceState

| Property | Default | Description |
|----------|---------|-------------|
| signals  | empty array | An array containing detected ICButtonStates that is updated each frame. |
| buttons  | empty array | Contains an array of buttonstates from 0...button_count for a given ICDevice |
| hats | empty array | Contains an array of hat states from 0...hat_count for a given ICDevice; note that the values here are integer bitvectors matching the specification provided by GMS |
| axis | empty array | Contains an array of axis states from 0...axis_count for a given ICDevice; note that the values here are decimal values |
| LH | AXIS_NO_VALUE | Contains the value of the Left Horizontal (lh_axis) |
| LV | AXIS_NO_VALUE | Contains the value of the Left Vertical (lv_axis) |
| RH | AXIS_NO_VALUE | Contains the value of the Right Horizontal (rh_axis) |
| RV | AXIS_NO_VALUE | Contains the value of the Right Vertical (rv_axis) |
| slot_id | none | Contains a duplicate of the ICDevice slot for up-referencing to the ICDevice table __INPUTCANDY.devices slot values |

## Utility Classes

### GetPlatformSpecifics

Created with: __IC.GetPlatformSpecifics()

Already created as:  __INPUTCANDY.platform

This class contains a summary of platform specific information for the active host OS.  

| Property |  Description |
|----------|--------------|
| device   | Value of the GML built-in variable os_device    | 
| emulated | true: running on a device emulator, false: no |
| type | Value of the GameMaker variable os_type |
| version | Value of the GML built-in variable os_version |
| browser | Value of the GML built-in variable os_browser |
| keypad_open | Result of GML's device_is_keypad_open() at creation time |
| touchscreen_supported | True when on a platform that supports touch |
| keyboard_mouse_supported | True when on a platform that supports keyboard and mouse |
| gamepads_supported | Result of GML's gamepad_is_supported() |
| internet | Result of GML's os_is_network_connected() |
| region | Result of GML's os_get_region() |
| config | Result of GML's os_get_config() |

## Main Classes

