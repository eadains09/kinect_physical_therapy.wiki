Class representing an entire movement, with methods to read from a file, manipulate the backing deque, and log keyframes.

**Movement()**
* Default and only constructor, initializes members

**virtual ~Movement()**

**void readKeyframes(std::string path)**
* read in keyframes from the file indicated by path.

**irr::core::vector3df readJointPoints(FileReader *file)**
* read a single vector if one is present at the location the FileReader is currently reading.

**irr::core::quaternion readJointQuat(FileReader *file)**
* read a single quaternion if one is present at the location the FileReader is currently reading.

**QuatFrame getSingleFrame(int frameNumber, double time)**
* Returns the result of a slerp from the QuatFrame at frameNumber to the QuatFrame at frameNumber+1 passing time/(QuatFrame at frameNumber+1's timestamp) as the argument for the slerp

**int getCurrFrameCount()**
* returns the number of keyframes contained by this movement

**void logFrames(std::string fileName)**
* logs the keyframes contained by this movement to the file specified by fileName.

**void popBackFrame()**
* Removes the back frame from the backing deque.

**void pushBackFrame(QuatFrame *frame)**
* Pushes a new frame onto the backing deque.

**deque<QuatFrame> getFrames()**
* returns the backing deque.

**QuatFrame* getBackFrame()**
* returns keyframe on the back of the deque without removing it.