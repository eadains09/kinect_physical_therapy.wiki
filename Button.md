* Button(ButtonSprite type, int x, int y, std::string image);
* Button(ButtonSprite type, int w, int h, int x, int y, std::string image);
* void setType(ButtonSprite type);
* ButtonSprite getType();
* void setPosition( int x, int y );
* void render(SDL_Renderer* renderer);
* bool isInside(SDL_Event *e);
* void freeButton();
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

