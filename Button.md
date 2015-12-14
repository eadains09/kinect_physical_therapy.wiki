* Button(ButtonSprite type, int x, int y, std::string image);
* Button(ButtonSprite type, int w, int h, int x, int y, std::string image);
* void setType(ButtonSprite type);
* ButtonSprite getType();
* void setPosition( int x, int y );
* void render(SDL_Renderer* renderer);
* bool isInside(SDL_Event *e);
* void freeButton();
* enum ButtonSprite
  * BUTTON_SPRITE_PLAY = 0,
  * BUTTON_SPRITE_RECORD = 1,
  * BUTTON_SPRITE_PAUSE = 2,
  * BUTTON_SPRITE_BACK = 3,
  * BUTTON_SPRITE_PHYSICIAN = 4,
  * BUTTON_SPRITE_PATIENT = 5,
  * BUTTON_SPRITE_ADD = 6,
  * BUTTON_SPRITE_DELETE = 7,
  * BUTTON_SPRITE_SAVE = 8,
  * BUTTON_SPRITE_KEYFRAME = 9,
  * BUTTON_SPRITE_PLAYBACK = 10,
  * BUTTON_SPRITE_FULLWORKOUT = 11,
  * BUTTON_SPRITE_SELECTEXERCISE = 12,
  * BUTTON_SPRITE_TOTAL = 13

