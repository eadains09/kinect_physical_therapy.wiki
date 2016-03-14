This file grew a little out of control as development went on, and should probably have been broken up into two or three functionally different files.

**ActionDisplay()**
* Default Constructor
* Sets playback to live, and displays only 1 body on screen.

**ActionDisplay(Controller *c, SDL_Window *w, SDL_Renderer *r, PlaybackType p, DisplayType d)**
* Currently does not work as intended
* Constructor for a initiating a display without a specific file
* Use cases are when the Physician is capturing keyframes, and when the patient wants to do the full workout (ie. all saved exercises)
* There should be no situation where this constructor is used with playback type RECORDED, even though it does not gracefully handle that situation.
* It currently does not have the code for looping through all exercises, so this use case is broken. It does work for capturing keyframes as expected however.

**ActionDisplay(Controller *c, SDL_Window *w, SDL_Renderer *r, PlaybackType p, DisplayType d, string pfile)**
* Used for initiating the display with a specified playback file.
* Should never be used with live only playback, because the point of live only is that there is no file playback, however method does not gracefully handle that situation.
* Use cases are doctor wanting to playback previously recorded exercise and patient specifying which exercise they want to do.

**void constructUniversalActionDisplay()**
* Initializes all variables that are consistent across all constructors. Called by each constructor at the end.

**string trimAddress(string pfile)**
* Gets the end of the file being passed in from file selector so that it is ready for opening.
* Probably should be called in the constructor actually receiving the file, instead of in the constructUniversalActionDisplay method.

**bool init()**
* Initializes the variables required for reading from the Kinect.
* Got this code from a Microsoft example, although it does not seem like the Microsoft code properly checks and returns failure values on initialization.

**virtual void run()**
* This method runs on a loop and manages what happens each frame

**double granularDiff(const SYSTEMTIME& from, const SYSTEMTIME& to)**
* Gets the difference between two times (passed in) down to the millisecond.
* Used for calculating slerps from one frame to another.

**virtual bool renderScreen()**
* Gets the bodies that need to be rendered to the screen for that frame.
* Pauses the recorded playback until patient is properly aligned with the recorded movement.
* Properly aligned is considered two or less joints being tracked out of alignment.

**bool renderFrame(int bitField)**
* Does the actual rendering of the basic frame: including buttons and text, and calls renderBody method on whichever relevant bodies need to be rendered.

**void renderBody(QuatFrame *currQuatBody, int bitField, int color)**
* Converts specified QuatFrame into a renderable BodyFrame and renders it in the color specified.

**bool frameFromKinect()**
* Gets a body from the kinect and stores in a QuatFrame.

**bool getSingleFrameFromFile(double elapsedTime)**
* reads a single frame from the input file, and logs the time it is being loaded for calculating slerps and pause time.

**virtual void handleKeyPresses(SDL_Event e)**
* Manages the manipulation of the display based on keyboard input.
* Different keys do different things based on playback type.
* Live Playback:
  * Space Bar: captures a single keyframe
  * D key: deletes last keyframe in the stack
  * S key: saves the current keyframe stack to a file
  * Backspace/Delete: loads the previous menu screen
* Recorded or Live-Recorded Playback:
  * Space bar: pause/unpause playback
  * Backspace/Delete: loads the previous menu screen

**virtual void handleButtonEvent(SDL_Event* e, Button *currButton)**
* Manages the manipulation of the display based on clicks on on-screen buttons

**void captureKeyframe()**
* Stores currently displayed body read from kinect (as Quatframe) on the top of the keyframe stack.

**void deleteLastKeyframe()**
* Pops off the top of the keyframe stack, resets time tracking

**void saveKeyframes()**
* Saves the keyframe stack to a file specified by user with file selector.

**void initFileSelector()**
* Set file selector up for opening

**void loadPrevDisplay()**
* Initializes a new display based on which screen the user came to this display from and loads that screen.

**void updatePauseTime(bool currPlay)**
* Manages pause time based on whether or not display is paused for playback.

**void togglePlaying()**
* Switches whether or not display is paused for playback, including changing which button is displayed.

**virtual bool loadMedia()**
* Opens playback file and reads the keyframes from it if successfully opened (does nothing if playback is set to LIVE)
* Loads buttons and text for screen based on playback type.

**bool loadText(std::string textureText, SDL_Color textColor)**
* Loads specified text to screen in color specified.

**virtual bool loadButtons()**
* Calls the correct method for which buttons to load based on playback type and sets their y position.
* Loads back button since all playback types require that button.

**void loadKeyframeButtons(int yPos)**
* Loads the buttons required for Physician capture keyframe screen, by adding them to a vector (initialized in DisplayBase) from which they will be rendered.

**void loadPlaybackButtons(int yPos)**
* Loads the buttons required for live playback screen, by adding them to a vector (initialized in DisplayBase) from which they will be rendered.

**virtual void close()**
* Closes the display, freeing all memory.

**bool tracking(int i)**
* Returns a boolean based on whether or not a joint should be tracked for matching up with recorded movement.
* Currently not tracking hands or feet.

**string getJointString(int type)**
* Converts Joint Type to string that can be rendered to screen for telling user what is not matching.
