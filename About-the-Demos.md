# Demos

This section describes the two demos provided with the project. 


## Artificial organisms demo

The goal of this demo is to simulate neuroevolution and learning on artificial organisms, with the goal of gathering food. Organisms have 7 input neurons: Sight left, Sight Forward, Sight Right, Energy, Energy Consumption, Angular Velocity and Velocity. From which two outputs are calculated: Acceleration and Rotation. 

The simulation runs in real time, where poorly performing members are removed and placed to the positions of alive members, inheriting their velocities. 

### Simulation

When starting the simulation, three buttons are provided on the HUD at the top. Pause, Play and Species. The Species view describes currently alive species with their statistics. Clicking on a species (map icon) opens up the view for this species, which contains all of the genomes under it. You can open a genome by clicking on it. This highlights the organism within the demo and provides a map of their neural network with its current inputs and outputs. 

![image](https://github.com/stetera/rtneat_godot/assets/167725988/9ded2c59-0fc3-4846-9e54-ec76effdb57c)


## XOR Demo

The goal of the XOR demo is to demonstrate that the algorithm is capable of finding a solution if one exists. While the demo is running, the best-performing Genome is displayed. Once a fitness of 3.99 is reached, the simulation is frozen and the best-performing member is displayed, as the program cycles through all inputs and displays their corresponding outputs. 

![image](https://github.com/stetera/rtneat_godot/assets/167725988/f6846a00-49c0-433b-928f-6a7c9c738e35)

The representation of the corresponding genome is then also printed into the output of the engine.

![image](https://github.com/stetera/rtneat_godot/assets/167725988/9cb11ca5-f437-4600-b12a-52f5c1c61994)

