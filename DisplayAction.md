**ActionDisplay()**

**ActionDisplay(Controller *c, SDL_Window *w, SDL_Renderer *r, PlaybackType p, DisplayType d)**

**ActionDisplay(Controller *c, SDL_Window *w, SDL_Renderer *r, PlaybackType p, DisplayType d, string pfile)**

**void constructUniversalActionDisplay()**

**bool init()**

**void initFileSelector()**

**virtual void run()**

**virtual bool renderScreen()**

**bool renderFrame(int bitField)**

**virtual void handleKeyPresses(SDL_Event e)**

**virtual void handleButtonEvent(SDL_Event* e, Button *currButton)**

**virtual bool loadMedia()**

**bool loadText(std::string textureText, SDL_Color textColor)**

**virtual bool loadButtons()**

**string trimAddress(string pfile)**

**void renderBody(QuatFrame *currQuatBody, int bitField, int color)**

**bool frameFromKinect()**

**bool getSingleFrameFromFile(double elapsedTime)**

**string getJointString(int type)**

**bool tracking(int i)**

**void captureKeyframe()**

**void deleteLastKeyframe()**

**void saveKeyframes()**

**void loadPrevDisplay()**

**void togglePlaying()**

**void loadKeyframeButtons(int yPos)**

**void loadPlaybackButtons(int yPos)**

**virtual void close()**