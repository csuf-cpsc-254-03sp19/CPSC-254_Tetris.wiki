---------------------------------------------------------------
    InputManager Class
    
    This class takes care of the keybindings and mouse presses.
    Keybindings are Up, Down, Left, Right, Q, Z, X, C.
    Button Presses are based on location on screen.
--------------------------------------------------------------- 
    Initialize each InputManager object with:
        - a keybinding for Up
	- a keybinding for Down
	- a keybinding for Left
	- a keybinding for Right
	- a keybinding for Q
	- a keybinding for Z
	- a keybinding for X
	- a keybinding for C
	- a flag to check if tapped
	- a flag to check if button pressed
	- the x location of the mouse
	- the y location of the mouse
	- the pos
	- the assigned game system	
-----------------------------------------------------
    InputManager()::reset_tapped_keys()
    
    This function will reset the tapped keys
-----------------------------------------------------
    InputManager()::check_events()
    
    This function will be used to respond to keypress
    and keyrelease events.
    Get the mouse location.
    For each event,
        Do the Quit functions.
	Do the Keydown functions.
	Do the Keyup events.
--------------------------------------------------