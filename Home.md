# Welcome to the Kinect Physical Therapy Wiki!

Our project uses a Microsoft Kinect to track the patient’s movements and give feedback as to how well they are doing the exercises. On screen, the patient will be able to see a model of how the movement should be done, which they can imitate, as well as the image the Kinect is seeing of their movements. The program gives (currently very rough) live feedback to the user about what they are doing wrong in their movements. This is intended to solve problems like the patient forgetting, or incorrectly doing, aspects of their physical therapy.

## Wiki Includes:
* Setting Up Project
* API
  

## Setting Up Project
* Clone this repository
* Download [Visual Studio](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx) (Community version works great)
* Download the following libraries/SDK:
  * [Kinect for Windows SDK 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
  * [SDL Development library](https://www.libsdl.org/download-2.0.php) (Should read something like "SDL2-devel-2.0.3-VC.zip" depending on version)
  * [Irrlicht SDK](http://irrlicht.sourceforge.net/downloads/) (Most recent stable version should work)
  * [SDL_TTF extension library](https://www.libsdl.org/projects/SDL_ttf/) - for rendering text in SDL (Should read something like "SDL2_ttf-devel-2.0.12-VC.zip" under Development Libraries header)