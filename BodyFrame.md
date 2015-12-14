* BodyFrame()
* BodyFrame(const BodyFrame& source)
* virtual ~BodyFrame()
* bool isReady()
  * Returns true if all necessary joints have been stored into joints array
* bool addJoint(irr::core::vector3df *currJoint)
  * Adds a single joint to the array of joints, increments currJointCount. Will return false if there are already the correct amount of joints in joint array.
* irr::core::vector3df** getJoints()
* int getCurrJointCount()
* void setTimestamp(double ts)
* double getTimestamp()