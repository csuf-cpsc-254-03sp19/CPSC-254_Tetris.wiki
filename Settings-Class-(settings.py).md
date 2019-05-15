------------------------------------------------------------------------

Settings Class

The settings object for the game. It contains all the scoring and high score information, as well as the game state and the tetronimo assembly.

------------------------------------------------------------------------

Initialize:

- Check which game state the game is in
- The teteronimo assembly state for managing how teteronimos are being created.
- The timer
- The type of the next teteronimo being created
- The total number of rows cleared
- The period at which the tetronimo timer accumulates frames.
- The minimum period for the tetronimo to fall
- The period at which the row of tetronimos is removed
- The period at wt which the row of tetronimos is removed
- The period at which the blocks flash
- The chache for the tetronimo time period
- The time accumulated
- The delta time accumulated for removing a single row.
- The delta time accumulated for the blocks flash
- The bounds of the tetronimo container. Left, right, top, and bottom
- The spawn position of the 0 tetronimo
- The spawn position of the I tetronimo
- The spawn position of the rest of the tetronimos
- The position to fill a row of grey blocks
- Checks if the tetronimo_timer_cur has been incremented
- The rows of tetronimos that are found
- The queue of randomly generated tetronimo types used
- A list of references to the tetronimo displays
- The saved tetronimo that the player saved
- The current tetronimo that is falling
- A reference to the tetronimos falling
- A reference to the tetronimo blocks
- A reference to the game objects
- A reference to the object factory
- The input manager for checking the user input
- A reference for the game system
- Text box score
- Text box highscore
- The sound buffers for the background sounds
- The song for the background music
- The song for the background music.
- The sound effects
- Set up the random seed
- The score for each line clear
- Highscore

------------------------------------------------------------------------

Settings::reset_tetronimo_assembly()

Resets the tetronimo assembly. Must be called after every game start

------------------------------------------------------------------------

Settings::rand_tetronimo_type()

Generates a random number for the tetronimo type

------------------------------------------------------------------------

Settings::update_tetronimo_type_queue()

Updates the tetronimo type queue by adding a new tetronimo type and deleting the old one

------------------------------------------------------------------------

Settings::update()

Updates the settings and the primary game mechanics

------------------------------------------------------------------------

Settings::change_all_blocks_to_grey()

Changes all the blocks to grey. Also removes any blocks past the tetronimo container bounds

------------------------------------------------------------------------

Settings::create_row_of_grey_blocks()

Creates a row of grey blocks

------------------------------------------------------------------------