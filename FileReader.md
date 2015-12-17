Class to read Keyframes from a file, used extensively in Movement.

**FileReader()**
* Default Constructor

**FileReader(string filePath)**
* Constructs a file reader to read from a particular file.

**bool isOpen()**
* Returns whther or not the file (if any) specified is currently open for reading.

**void findFileStart()**
* Navigates to the beginning of the significant part of the file.

**bool findKeyframeStart()**
* Navigates to the location of the next keyframe in the file.

**double findTimestamp()**
* Returns the timestamp if one is present at the location the FileReader is currently reading.

**bool findJointStart()**
* Finds the beginning of the JSON structure representing a Joint

**double findDouble()**
* Returns the value of the next double in the file

**void closeFile()**
* Closes the file