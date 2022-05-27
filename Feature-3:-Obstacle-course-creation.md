## Objective
Create maps with obstacles to test the features of the car.
## Description
Now that we have a vehicle with basic functionalities ready, it's time to create a map with a driving environment that resembles the real-life! The map has fixed obstacles and moving obstacles such as buildings and other cars. As there is a technical limitation of what a car in an emulator can do, we got an inspiration from racing games and designed the car to move like in a game. 

The maps shall include features and elements that will be able to test all of the assisted driving features. Therefore the maps include still-standing and moving obstacles as well as like cliff-like objects, these three different types of obstacles will be handled by the assisted driving features and because of that you will be able to navigate through these maps with ease.   


## Requirements
### Functional Requirements:
1. The application shall provide different courses with fixed-/moving obstacles.
2. The SMCE shall implement the maps from FR 3.1.
3. The map shall be navigable with the features implemented in milestone 1 and milestone 2.
4. The car shall respawn if it would happen to fall off the map.
5. The moving obstacles shall be able to displace the car's position

### Non-Functional Requirements:
1. The location, distance and boundaries of fixed and moving obstacles should be clear and consistent with emulator physics and the user's perspective.
