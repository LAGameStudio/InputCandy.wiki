This page describes the methods of __INPUTCANDY created in the New_InputCandy() function.  You do not need to call New_InputCandy() directly, as it is called for you by __Private_Init_InputCandy() which is in turn called by Init_InputCandy_Advanced().   You can use this reference if you want to delve deeper into understanding InputCandy's underlying functionality.

A brief overview of concepts is found in [[InputCandy:Advanced Under The Hood]].

You can call these methods using ``__IC.<method-name>`` or ``__INPUTCANDY.interface.<method-name>`` or ``global.INPUTCANDY.interface.<method-name>``

| Method | Purpose / Description |
|--------|-----------------------|
| Step() | Call this in a controller object's Step event, once per frame/room, whenever Input needs to be polled |
| ClearActions() | Empties the action list. You probably won't need this. |
| Action( .. ) | Installs a new action.  You can call it with 3, but it can take up to 7 parameters: **verb_string** - the name of your action you will look it up by,  **default_gamepad **- this expects an IC_ button code, like IC_dpad_U, for gamepad default suggestion, IC_none otherwise/default, **default_keyboard**- this expects an IC_ button code, like IC_key_A, for gamepad default suggestion, IC_none otherwise/default, **default_mouse** - IC_mouse_left, IC_mouse_right, IC_mouse_middle, IC_mouse_scrollup, IC_mouse_scrolldown or IC_none (default), **group** - another string that groups actions together (optional), **is_directional** - a true/false value indicating this is for a dpad, hat or axis (false by default), **requires_angle** - a true/false value that further specifies we are expecting a vert/horiz axis to be used (false by default), **enabled** - optional, a true/false (true is default) that starts this action as deactivated or activated ...  returns the newly added index in the master actions list |
| ActionPush( in ) | The value for **in** is a modified version of an [[InputCandy:Advanced Class Reference|ICAction Object]], the action is copied into the list rather than assigned directly, so you can continue to modify your action object if you need to provide variations of the same and provide it to subsequent calls to ActionPush() ... returns the newly added index in the master actions list -- this is the best way to create actions, but not the only way |
| Action_ext( name, group, gamepad, gamepad_combo, keyboard, keyboard_combo, mouse, mouse_combo, mouse_keyboard_combo, is_directional,			requires_angle,	held_for_seconds, fire_limit, released, enabled, forbid_rebinding ) | Another way to define an action, returns the newly added index in the master actions list |
| Actions( action_list ) |  Alternatively, you can install an action list from an array of struct source, using the template for actions defined in New_ICAction() |
| ActivateAction( action_index ) | Sets enabled to true on the action.  Actions that are enabled are triggered. |
| DeactivateAction( action_index ) | Sets enabled to false on the action.  Actions that aren't enabled are ignored. |
| IsActionEnabled( action_index ) | Queries the value of the action's enabled flag.  This is a formal function, it may be just as fast to look it up directly, but it protects the value from being modified unintentionally |
| DeactivateGroup( group_name ) | Deactivates (enabled=false) all actions belonging to the same group_name, note that this string may be case sensitive |
| ActivateGroup( group_name ) | Activates (enabled=true) all actions belonging to the same group_name, note that this string may be case sensitive |
| GetAction( name, (group_name) ) | Gets the action_index of the action by name, or by name and group_name.  If there is no match, returns none |
| GetActionGroup( group_name ) |  Returns a list of action indexes referring to actions in the same named group.  Pass string "None" for ungrouped actions. |
| ActionCheck( player_number, action_name, (group_name) ) |  Checks a specific player&device&binding pairing for presence of a provided action currently for a specific player_number. _This is not the recommended way of checking an action but it can be used._ It is faster to use IC_Match.  Returns true if the action is being matched, false if is not. |
| ActionCheckReleased( player_number, action_name, (group_name) ) | Same as above but returns true only on release of the action. |
| ActionCheckAny( action_name, (group_name) ) | Checks if any player is currently performing the action, similar to ActionCheck |
| ActionCheckReleasedAny( action_name, (group_name) ) ) | Checks if any player is releasing the action, similar to ActionCheckReleased |
| Match( player_number, action_index ) | This is the **fastest** way to check and is exposed as IC_Match() global function.  Uses no strings, so the test is extremely fast.  Use this to interpret your actions.  |
| KeyHeld( ic_code ) | Expects a valid IC_code for keyboard devices.  Cannot check a Directional like IC_wasd.  Returns the number of frames a key has been held for, or 0 if it is not being held. |
| KeyDown( ic_code ) | Expects a valid IC_code for keyboard devices.  Cannot check a Directional like IC_wasd.  Returns true if the key is down, false if it is not. |
| KeyUp( ic_code ) | Similar to the above, returns true if the key is up, false if it is not. |
| KeyReleased( ic_code ) | Returns true if the key has recently been released, false otherwise. |
| KeyPressed( ic_code ) | Returns true if the key has recently been pressed, false otherwise. |
| GetMouseState( ic_code ) | Expects a valid IC_code for mouse buttons and scroll wheel.  This function maps to the values of other Mouse* functions explained in the next few rows of this table. |
| MouseLeftHeld() | Returns the number of frames that the mouse left button has been held.  0 if not |
| MouseRightHeld() | Returns the number of frames that the mouse right button has been held.  0 if not |
| MouseMiddleHeld() | Returns the number of frames that the mouse middle button is being held.  0 if not |
| MouseScrolledUp() or MouseWheelUp() | Returns the GML function value for mouse_wheel_up() |
| MouseScrolledDown() or MouseWheelDown() | Returns the GML function value for mouse_wheel_down() |
| Signal( player_number, IC_code) | Directly checks a signal for a player_number, bypassing the Actions system, -1 means "none", otherwise # of frames its been held for.  Note that a signal IC_code cannot be a directional IC_code, and must appear in the signals table.  Also note that signals only come from gamepads, not mice or keyboards. |
| SignalAny( IC_code ) | Directly checks a signal for any player, bypassing the Actions system, -1 means "none", otherwise # of frames its been held for.  Note that a signal IC_code cannot be a directional IC_code, and must appear in the signals table.  Also note that signals only come from gamepads, not mice or keyboards. |
| SignalReleased( player_number, IC_code ) | Returns true only when a signal has recently been released. Similar to the above Signal* functions |
| SignalAnyReleased( IC_code ) | Directly checks a signal for any player, bypassing the Actions system, returning true when a signal has been released or false otherwise |
| GetHatSignal( player_number, hat_number ) | Returns the signal struct for a hat matching the index (0...hat_count-1) as a state like ``{ up: false, down: false, left: false, right: false, not_available: false }`` ... if the hat is not on the device, then not_available will be set to true |
| 




Note the difference between "player_number" and "player_index" -- an index is 0...X, whereas number is 1...X+1 (where X is the value for max global players).  Essentially, ``__INPUTCANDY.players[player_index] == __INPUTCANDY.players[player_number-1]``
