## Objective
To make the car stop when an obstacle is detected in its path.

## Description
With the use of the sensors angled parallel to the ground now on the car, the car should be able to stop when it detects an object in the path it is currently driving in so that the driver avoids the risk. This function was implemented in the Arduino code, which allow the driver to get close to the obstacle but never collide to it. When an obstacle is encountered, the driver can take advantage of 'finding path' option via the controller to find an obstacle free path. On the Android controller, there are buttons for "Find right path" and "Find left path"; these buttons will rotate the car in the specified direction until the car detects an obstacle free path which it can drive straight in. 

## Functional Requirements:
1. [The car shall stop its current movement when a fixed obstacle is detected.](https://github.com/DIT113-V22/group-13/issues/35)
2. [The car shall be able to find a clear path when surrounded by obstacles](https://github.com/DIT113-V22/group-13/issues/37)
3. [The car shall disallow movement in the direction of a close obstacle.](https://github.com/DIT113-V22/group-13/issues/35)

## Non-Functional Requirements:
1. The car shall alert the user of an obstacle on its way.
> Note: requirement implemented in the serial in obstacle detection
