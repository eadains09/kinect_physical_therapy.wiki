## API - Reference

### Display Classes
* [Controller](/eadains09/kinect_physical_therapy/wiki/Controller)
* [DisplayBase](/eadains09/kinect_physical_therapy/wiki/DisplayBase) - Parent of all other classes starting with Display
* [DisplayMain](/eadains09/kinect_physical_therapy/wiki/DisplayMain) - Opening menu, navigates either to DisplayPatientMenu or DisplayPhysicianMenu
* [DisplayPatientMenu](/eadains09/kinect_physical_therapy/wiki/DisplayPatientMenu)
* [DisplayPhysicianMenu](/eadains09/kinect_physical_therapy/wiki/DisplayPhysicianMenu)
* [DisplayAction](/eadains09/kinect_physical_therapy/wiki/DisplayAction) - Where most of the time/code is spent, both DisplayPatientMenu and DisplayPhysicianMenu navigate here, with different settings
* [Button](/eadains09/kinect_physical_therapy/wiki/Button)

### File IO
* FileReader
* FileWriter

### Bodies
* Movement - class that contains all frames of an exercise read in from a file
* QuatFrame - a single frame (25 joints) stored as quaternions
* BodyFrame - a single frame (25 joints) stored as points
* Joint - Deprecated, intended to be a wrapper class for a single joint

### Other
* main - entry into program