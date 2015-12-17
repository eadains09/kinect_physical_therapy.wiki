QuatFrame is a class used to represent a body using quaternions. It also contains members and methods for generating "bones", the difference vectors between joints and their parents, as well as a deprecated joints array that stores the points of joints. 

**QuatFrame()**
* Default constructor, initializes members.

**QuatFrame(BodyFrame)**
* deprecated. Initialize a QuatFrame from a  BodyFrame.

**QuatFrame(const QuatFrame& source)**
* copy constructor, performs deep copy of member arrays.

**virtual ~QuatFrame()**

**void init()**
* Initializes the QuatFrame provided isReady() returns true.

**irr::core::vector3df *getPoint(int)**
* returns the vector representing the position of the indicated joint.

**irr::core::vector3df *getBone(int)**
* returns the vector representing the difference between the indicated joint and its parent.

**int compare(QuatFrame *other)**
* returns a bitfield in which the first 25 bits represent boolean values indicating whether or not the quaternion of the joint at that index is "significantly" different to the corresponding quaternion in other. ie if two QuatFrames differ only with regard to the 1th joint compare would return 000..0010, the 2th joint 000...0100, both 000...0110, etc.

**QuatFrame *slerp(const QuatFrame& next, irr::f32 time)**
* returns a QuatFrame representing the interpolation between _this_ QuatFrame and the _next_ with the balance between the two indicated by the value of time, with 0 returning _this_ 1 returning _next_ etc.

**bool addJoint(irr::f32 x, irr::f32 y, irr::f32 z)**
* Add a vector joint by its values

**bool addJoint(const irr::core::vector3df& joint)**
* add a vector joint from an existing vector.

**bool addQuatJoint(const irr::core::quaternion& joint)**
* Add a quaternion joint.

**bool isReady()**
* returns whether or not we have sufficient information to completely represent a body.

**void initBodyFrame(BodyFrame *frame)**
* Initialize a BodyFrame from a ready QuatFrame.

**void addMidSpine(const irr::core::vector3df& mid)**
* deprecated. Adds a midSpine vector

**irr::f32 getBoneLength(int i)**
* return the unscaled default length for a given bone.

**void setTimestamp(double ts)**
* sets the timestamp for this QuatFrame.

**double getTimestamp()**
* returns the timestamp for this QuatFrame.

**void writeFrame(FileWriter *currFile)**
* Write this QuatFrame out to file.