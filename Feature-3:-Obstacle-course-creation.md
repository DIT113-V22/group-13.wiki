## Objective
Create maps with obstacles to test the features of the car.
## Description
Now that we have a vehicle with basic functionalities ready, it's time to create our first map to further develop our functionalities! The map has fixed obstacles to resemble an obstacle course. As there is a technical limitation of what a car in an emulator can do, we got an inspiration from racing games and designed the car to move like in a game. 

The maps shall include features and elements that will be able to test all of the assisted driving features. Therefore the maps include still-standing obstacles as well as like cliff-like objects, these two different types of obstacles will be handled by the assisted driving features and because of that you will be able to navigate through these maps with ease.   


## Requirements
### Functional Requirements:
1. [The application shall provide a course with fixed obstacles.](https://github.com/DIT113-V22/group-13/issues/9)
2. [The map shall be navigable with the features implemented in milestone 1 and milestone 2.](https://github.com/DIT113-V22/group-13/issues/9)
3. [The map shall have a clear finish line](https://github.com/DIT113-V22/group-13/issues/8)
4. The car shall respawn if it would happen to fall off the map.
> Note: functional requirement 4 was not necessary to implement as SMCE offers a single spawn point and the user can easily manually respawn the car in a safe location.

### Non-Functional Requirements:
1. The location, distance and boundaries of fixed obstacles should be clear and consistent with emulator physics and the user's perspective.
> Note: this requirement was manually tested prior to merging the map with MASTER
