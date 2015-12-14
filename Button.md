* Button(ButtonSprite type, int x, int y, std::string image)
  * Constructor using default button size
  * In vals:
    * type - what kind of button it is
    * x - x position of button on displayed screen
    * y - y positoin of button on displayed screen
    * image - name of file where button image is stored
* Button(ButtonSprite type, int w, int h, int x, int y, std::string image)
  * Constructor using specified button size
  * In vals:
    * type - what kind of button it is
    * w - width of button
    * h - height of button
    * x - x position of button on displayed screen
    * y - y positoin of button on displayed screen
    * image - name of file where button image is stored
* void setType(ButtonSprite type)
* ButtonSprite getType()
* void setPosition( int x, int y )
  * Sets position of button in destination (SDL_Renderer). i.e. where the button will be seen on the displayed screen
* void render(SDL_Renderer* renderer)
  * Renders the button on the specified renderer. Once texture is copied over to renderer it must be deleted, otherwise it will be a memory leak when function is called again.
* bool isInside(SDL_Event *e)
  * Takes in an SDL_Event of MOUSEBUTTONDOWN, checks the position of the click against the position of the button on the screen. Returns true if button has been clicked.
* void freeButton()
  * Deletes button's Surface and Texture, should any exist.
* enum ButtonSprite
  * BUTTON_SPRITE_PLAY
  * BUTTON_SPRITE_RECORD
  * BUTTON_SPRITE_PAUSE
  * BUTTON_SPRITE_BACK
  * BUTTON_SPRITE_PHYSICIAN
  * BUTTON_SPRITE_PATIENT
  * BUTTON_SPRITE_ADD
  * BUTTON_SPRITE_DELETE
  * BUTTON_SPRITE_SAVE
  * BUTTON_SPRITE_KEYFRAME
  * BUTTON_SPRITE_PLAYBACK
  * BUTTON_SPRITE_FULLWORKOUT
  * BUTTON_SPRITE_SELECTEXERCISE
  * BUTTON_SPRITE_TOTAL

