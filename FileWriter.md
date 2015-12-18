Class that writes JSON to a file, contains the methods necessary to write out keyframes as they are currently represented.

**FileWriter()**
* Default Constructor

**FileWriter(string fileName, string header)**
* Constructs a FileWriter to write to a specific file

**void openKeyFrame()**
* Inserts the necessary symbols to open an element in a JSON array into which a keyframe can be placed.

**void logTimestampMidspine(double timestamp, irr::core::vector3df midspine)**
* Logs the timestamp and midSpine members of the JSON structure representing a keyframe

**void logDataQuat(float x, float y, float z, float w)**
* Writes a quaternion.

**void logDataPoint(float x, float y, float z)**
* Writes a point

**void closeBodyFrame()**
* Inserts the necessary symbols to close an element in a JSON array.

**void closeKeyframe()**
* Inserts the necessary symbols to close a JSON structure representing a keyframe.

**void closeFile()**
* Closes the file

**void addComma()**
* Writes a comma to the current position in the file