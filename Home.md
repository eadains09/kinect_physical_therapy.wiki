# Welcome to the Kinect Physical Therapy Wiki!

Our project uses a Microsoft Kinect to track the patient’s movements and give feedback as to how well they are doing the exercises. On screen, the patient will be able to see a model of how the movement should be done, which they can imitate, as well as the image the Kinect is seeing of their movements. The program gives (currently very rough) live feedback to the user about what they are doing wrong in their movements. This is intended to solve problems like the patient forgetting, or incorrectly doing, aspects of their physical therapy.

## Wiki Includes:
* Setting Up Project
* [API - Reference](/eadains09/kinect_physical_therapy/wiki/API)
  

## Setting Up Project
* Clone this repository
* Download [Visual Studio](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx) (Community version works great)
* Download the following libraries/SDKs (I suggest storing them all in a folder somewhere called something like visual_studio_libs, if given the option, or the default location works well for the Kinect SDK):
  * [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
  * [SDL Development library](https://www.libsdl.org/download-2.0.php) (Should read something like "SDL2-devel-2.0.3-VC.zip" depending on version)
  * [Irrlicht SDK](http://irrlicht.sourceforge.net/downloads/) (Most recent stable version should work)
  * [SDL_TTF extension library](https://www.libsdl.org/projects/SDL_ttf/) - for rendering text in SDL (Should read something like "SDL2_ttf-devel-2.0.12-VC.zip" under Development Libraries header)
* Set up Visual Studio Project
  * New Project -> Visual C++ -> Empty Project -> Give it a name and location -> Save
  * Now you need to tell Visual Studio where to find the header files for all the libraries you just downloaded.
  * Follow the steps described [here](http://lazyfoo.net/tutorials/SDL/01_hello_SDL/windows/msvsnet2010u/index.php) for SDL, Irrlicht and SDL_TTF and the steps described [here](https://electroniclunch.wordpress.com/2013/01/14/kinect-tutorial-c/) for the Kinect. (Could probably follow the steps in the first one for all 4, but I have not tested that theory.) You can start both of these instructions at the part *after* creating the project.
    * This project is using 32 bit binaries meaning you should choose the x86 lib folders when given the option
    * Also the instructions tell you to copy the .dll file either into the project's working directory, or your system directory. In some cases I copied them into the project's working directory and therefore they are in the repository, I would suggest deleting them and adding your own, in case you are working off of a different version.
      * SDL has 1 .dll file: SDL2.dll
      * SDL_TTF has 3 .dll files: libfreetype-6, SDL2_ttf, and zlib1
  * Add all the files from the project repository that you cloned earlier
  * Compile and run

## Resources
For more information/tutorials on setting up and using different aspects of the project I suggest these sites:
* Kinect: [https://electroniclunch.wordpress.com/2013/01/14/kinect-tutorial-c/](https://electroniclunch.wordpress.com/2013/01/14/kinect-tutorial-c/)
* SDL: [http://lazyfoo.net/tutorials/SDL/index.php](http://lazyfoo.net/tutorials/SDL/index.php)