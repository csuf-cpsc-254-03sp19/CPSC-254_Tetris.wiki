---------------------------------------------------------------
    ObjectFactory Class
    
    The object factory for creating game objects of different types.
--------------------------------------------------------------- 
    Initialize each ObjectFactory object with:
        - The current dynamic game object id. Incremented after every game object is created.
	- The game objects being created.
	- The pygame sprites being used for creating the game objects.
	- The fonts for the text boxes.		
	- A reference to the settings.
	- A reference to the input manager. 
-----------------------------------------------------
    ObjectFactory()::create_test_obj()
    
    This function creates the test object.
-----------------------------------------------------
    ObjectFactory()::create_gui_wall()
    
    This function creates the gui wall object.
-----------------------------------------------------
    ObjectFactory()::create_text_box()
    
    This function creates the text box object.
    Assign the current font being used.
    Assign the text box being created.
-----------------------------------------------------
    ObjectFactory()::create_teteronimo_falling()
    
    This function will create the teteronimo falling.
    Assign the teteronimo falling to be created.
-----------------------------------------------------
    ObjectFactory()::create_teteronimo_block()
    
    This function creates the teteronimo falling.
    Assign the sprites for the teteronimo block.
    Assign the name of the current sprite being gathered.
    Assign the current sprites to be gathered.
    Assign the teteronimo falling to be created.
-----------------------------------------------------
    ObjectFactory()::create_teteronimo_display()
    
    This functions creates the teteronimo display.
    Assign the sprites for the teteronimo block.
    Assign the name of the current sprite being gathered.
    Assign the current sprites being gathered
    Assign the teteroimo displaybeing created.
-------------------------------------------------- 