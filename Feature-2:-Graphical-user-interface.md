## Objective
To create a controller with a joystick which instantly sends user input to the emulator.

## Description
Now we have a car in the emulator, and we also have the code ready to move the car! The most basic way of driving the car is by typing input that corresponds to the movement via serial in the SMCE-godot. However, this is not how you would like to control a car! As our car in the emulator resembles a car in a racing game, we were convinced that it would be the best to have a controller that resembles a game controller, so that most users can easily maneuver it without having to put too much effort in learning how to use the controller.

For these reasons, we developed a controller with a form of a joystick which enable you to move to eight direction. As it usually is in the game, you accelerate by pulling the joystick outwards and stop movement by letting the joystick off. Plus, we have some extra buttons to help assistance-driving.

For the last, the controller should be connected to the emulator. To do this, we used a technology called MQTT which enables machine to machine communication. Now you can drive the car on your computer with the controller on your mobile device! Cool, isn't it?


## Requirements
### Functional Requirements:
1. [The application shall feature simple navigation controls.](https://github.com/DIT113-V22/group-13/issues/13)
2. [The application shall be able to connect to the car.](https://github.com/DIT113-V22/group-13/issues/14)
3. [The car shall be navigable with the implemented car control Application.](https://github.com/DIT113-V22/group-13/issues/14)

### Non-Functional Requirements:
1. [The car shall be responsive to user input from the application.](https://github.com/DIT113-V22/group-13/issues/15)
>Note: although it wasn't the primary aim, the UI improvement also made quality improvements to the responsiveness of the car
## Finished product:
![alt text](https://github.com/DIT113-V22/group-13/blob/master/Documentation/images/Application.png)
