------------------------------------------------------------------------

TextBox Class

The primary game object abstract class. All game object types are inherited from  this class. It contains a dictionary of sprite images, a position in 2D world space, and a collision box. The selection of the default sprite must be chosen by the inherited constuctor.

------------------------------------------------------------------------

Initializers:
- Checks if the text box needs to be aligned to the bottom left.
- The original x position.
- The original y position.
- The text of the text box.
- The color of the text in the text box.
- The font being used to render the text in the text box.

------------------------------------------------------------------------

TextBox::set_text()

The current sprite image object being used for setting and rendering

------------------------------------------------------------------------

TextBox::get_text()

The current sprite image object being used to get the rendered object

------------------------------------------------------------------------