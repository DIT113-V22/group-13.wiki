![](https://github.com/DIT113-V22/group-13/blob/master/misc/snaildrive.png)
# Welcome to the SnailDrive wiki!

# About SnailDrive Project
The SnailDrive is an open source project based on the [SmartCar Platform](https://github.com/platisd/smartcar_shield/wiki). The SmartCar platform contains with a miniature vehicle and robotics platform based on Arduino and the Smartcar shield libraries for vehicle modifications. In the SmartCar emulator the platform provides, the SnailDrive project has been developed with its unique driver-assistance features.

## Motivation
With the plentiful open source projects on the web, it is very accessible to have a simple toy car on individuals' computer today. However, we as software developers wanted more than just a toy car with basic functionalities. We dreamed about developing a more realistic car with consideration of topical interest in the real automobile industry! First, instead of using a default map provided by the SmartCar platform, we wanted to create a driving environment which mimics the real world. Second, although the car is build in an emulator, we wanted users to have a chance to drive the car as they intend rather than let the program drives it. Last but not least, as autonomous driving has been an undoubted topic of interest, we decided to build a certain driver-assistance system into our car in a SmartCar emulator(SMCE). 

## What does the SnailDrive have?
* **Car as hardware**: To satisfy diverse users' need, we provides cars with a number of colors. Moreover, the cars are equipped with 22 infrared sensors which help the cars to detect cliffs and objects within the detection range of 40 units.
* **Car as software**: Several methods are constructed in Arduino to enable driver-assistance functions. Based on the data gathered from the sensors, the car increases safety in driving in terms of cliff avoidance and object avoidance.
* **Controller**: The controller is equipped with a joystick to control the direction of the car movement, buttons for rotation, cruise control and using the sensors to find a new clear path. Moreover, the controller is developed for Android devices so that users can easily control the car in the emulator with their own mobile devices.
* **Map**: The map consists of 3D-objects that resembles real-life objects such as traffic lanes, other actors on the roads, bridge, buildings and plants. The structure of map has been constructed based on the district of [Inom Vallgraven](https://goo.gl/maps/7Z4gBC8krxAfyzKc9) in Gothenburg, Sweden. This will give a chance to the residents of Gothenburg to drive the car in a familiar environment. For those of you who are not familiar with Gothenburg - this is your chance to explore the heart of the city of Gothenburg!
![alt text](https://github.com/DIT113-V22/group-13/blob/master/Documentation/images/Map.png)







