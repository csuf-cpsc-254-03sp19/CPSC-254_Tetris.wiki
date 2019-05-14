----------------------------------------------------------------
    GameSystem class
    
    The primary game system that is the skeleton of the entire game.
    It contains the setup functions as well as the main game loop
    and collision detection functions.
----------------------------------------------------------------
    Initialize each GameSystem object with:
        - a flag that checks if the game is currently active.
	- a time the current time elapsed in milliseconds.
	- the pygame clock for limiting the framerate.
	- a backbuffer being rendered to.
	- an assortment of RGB assigned colors
	- a collection of buttons for the title screen.
	- an input manager for managing keyboard and mouse input.
	- a game object factory for creating the game objects.
	- a settings object for managing the gameplay code.
	- game objects for the game. Keys are the game object ids.
	- test object references.
	- GUI tile objects.
	- GUI text objects.
	- the tetronimos falling. This is updated every frame
	      from objects gathered from the game_objects dictionary.
	- the tetronimo blocks created by the tetronimos falling.
	      Also includes blocks that have already landed.
	- the tetronimo displays.
	- the pygame sprite images.
	- the fonts for the text boxes.
	- an instance to create the settings object.
	- an instance to create the game object factory.
	- attach all the objects to the object_factory, tetronimos_falling,
	      teteronimo_blocks, input_manager, game_system, settings, and
	      the input manager	      
----------------------------------------------------------------------------
    GameSystem()::start_program()
    
    This function starts off the program, initializing pygame
    and loading all the sprites, sounds and fonts
----------------------------------------------------------------------------
    GameSystem()::load_sprites()
    
    Loads all of the sprites from the images folder.
    Assign the image folder url.
    The current sprite image being loaded.
    Not to be confused with the sprite image class.
----------------------------------------------------------------------------
    GameSystem()::load_sprite()
    
    Load a single sprite form the images folder.
----------------------------------------------------------------------------
    GameSystem()::load_fonts()
    
    Loads all the fonts for the game engine
    Assign the fonts url
    Load all the fonts individually
----------------------------------------------------------------------------
    GameSystem()::load_font()
    
    Load an individual font file.
    Assign the current font being loaded.
----------------------------------------------------------------------------
    GameSystem()::setup_pygame()
    
    Set up the pygame module.
    Create the pygame module.
    Get the pygame clock.
    The backbuffer of the game.
    Set the caption for the game window.
----------------------------------------------------------------------------
    GameSystem()::setup_title_screen()
    
    Assign the code for setting up the title screen
    Assign the high score file
    Assign the high score number
    Button(font, color, x, y, width, height, text = '')
----------------------------------------------------------------------------
    GameSystem()::title_screen_update()
    
    The code for the title screen update
    Assign the mouse position
        Play Tetris Button
	    Start the Game System
	Quit Button
    If Mouse is over a button, then change to red, otherwise; stay same color
        For play Tetris Button
	And for Quit Button
----------------------------------------------------------------------------
    GameSystem()::setup_classic_game()
    
    Sets up a classic game map
    Load the gameplay game map
    The text for the text boxes
    The color of the text for the text boxes
    Create all the text boxes for the same gui.
    Read in highscore from high_score.txt file
    If the score is less than or equal to highscore, then print highscore
    If the score is greater than the highscore then print highscore will turn to score number
    Create the teteronimo display objects
----------------------------------------------------------------------------
    GameSystem()::load_map_gameplay()
    
    Loads the game map for the classic tetris game.
    First clear the previous game objects.
    Use with to ensure that the file is read entirely.
        The text containing all the characters for the map objects.
	The current x position of the current map object being read from.
	The current y position of the current map object being read from.
	    Go through every character and create the correct map object from it.
		Choose a different sprite based on the character.
----------------------------------------------------------------------------
    GameSystem()::load_map_game_over()
    
    Loads the game over map after the player loses.
    First clear the previous game objects.
----------------------------------------------------------------------------
    GameSystem()::clear_gameplay_objects()
    
    Clear all these gameplay objects.
    Assign the current game object from being deleted.
    Assign the tag of the current game object to be deleted.
----------------------------------------------------------------------------
    GameSystem()::main_loop()
    
    The main loop for updating the game objects and updating all of the engine components.
    At the entrance to the main loop,
        The game will continue to loop until is_active is set to false.
	Manage the frame rate to 60 fps.
	Reset the tapped keys in the input manager.
	Check the keyboard input events.
	If the q key is pressed, then exit the game.
	Otherwise, update the game state.
	    Gather the game object types
	    Update the game objects
	    Update the teteronimos falling.
	        The current game object being updated
		Only update game objects that are active
	    Update the teteronimos displays.
	        The current game object being updated
		Only pupdate game objects that are active
            Update the collision detection
	Render the game objects
    Lastly, clean up the game engine when finished.
----------------------------------------------------------------------------    
    GameSystem()::destroy_objects_marked_for_deletion()
    
    Destroy the game objects that are marked for deletion
    Initialize the empty keys of the dictionary
    For each key,
        Assign the current game object to be deleted
	If marked for deletion,
	    remove the game object from the game object dictionary.
	For all these keys, pop/remove the keys.
----------------------------------------------------------------------------
    GameSystem()::render_objects()
    
    Render all the game objects to the screen.
    Default set buffer to render a black screen.
    Otherwise, fill the back ground with black first
    Then, Render every object in the group. Render every object by layer from 0 to 3.
    And for each object in the group, 
        Assign the current game object to be rendered.
	Only render game obects that are active
	If active,
	    Assign the current sprite of the game object being rendered
	    If no image, don't render it.
	    Update the object rect for the rendering process
	    Assign the current image being rendered.
	    Assign the rect of the current image being rendered.
	    Blit the sprite to the backbuffer.
    Lastly, swap the backbuffer.
----------------------------------------------------------------------------
    GameSystem()::gather_objects()
    
    Gathers all of the game objects by tag type for processing.
    By First, clear all the previous game object references.
    Then, gather all the game objects and place them in their proper dictionaries.
    And for each object,
        Assign the current game object to be examined.
	Assign the current game object id
	Check the tag to tell which dictionary to put the object reference in.
----------------------------------------------------------------------------
    GameSystem()::clean_up()
    
    Cleans up the game system after it is finished working. Exit pygame
-------------------------------------------------------------------------