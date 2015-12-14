**Controller()**
* Constructor
* Calls init method, if it returns true, calls DisplayMain constructor and sets view to point to that instance. Else it sets all pointers to NULL and does not launch a window.

**void runDisplay()**
* Calls the run method of whichever Display screen is currently active. Run is a virtual method of DisplayBase, so all child classes will have one.

**void switchDisplays(DisplayBase* newDisplay)**
* Closes the display currently active, and activates the new display being passed in by setting that display to view and calling its run method, thereby transferring program control to the new display

**void closeDisplay()**
* Called (indirectly) once the windows x or close button has been clicked, will close the current display, as well as SDL. 
* Because of the way the transfers of control work (probably not ideally) this function will not be called until all previous displays that have ever been run have exited their run functions, control will traverse backwards from current display to first display,then back to main function, which calls this function.

**bool init()**
* Inits SDL variables (Window, Renderer, and font library) that will be universal to all display screens, returns true if they are all successfully initialized, false otherwise.