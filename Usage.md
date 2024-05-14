

# Starting the project
This section highlights the structure of this project and how to use it. If you already have the project running but are interested to read more about the Demos, then see: [Demos](https://github.com/stetera/rtneat_godot/wiki/About-the-Demos)
<br/>

## Preparing the engine and project
In order to get started, make sure you have Godot engine installed and ready. The engine can be found here: [GodotEngine](https://godotengine.org/). This project was written in Godot 4.2.1, but the the current newest version of writing this is 4.2.2, as such the project doesn't require porting between versions. 

Download the Zip file and extract it (or any other preferred method). Open Godot and within Godot's project manager **Import** the project by clicking the import button at the top left and navigating to the `project.godot` file. <br/>

![image](https://github.com/stetera/rtneat_godot/assets/167725988/60121713-3287-46cf-a02f-807b68dce1e6)

<br/>

***

## Play or edit
This should result in the project getting imported and loaded. The project can be launched with the Play button at the top-right of the screen. <br/>

![image](https://github.com/stetera/rtneat_godot/assets/167725988/46cb188d-3471-4080-8899-23b8d746dd5e)

<br/>

## Singletons
If you are unable to start the project, ensure all Singletons classes are loaded. These can be found in the engine at the Top Left -> Project -> Autoload. See the list of singletons to load below: <br/> 

![image](https://github.com/stetera/rtneat_godot/assets/167725988/5a54e1f1-6b8c-4f62-9f00-eaf17366cf4e)


***
<br/>

# Project structure and classes

## Project structure
This project was written with a large focus on controllers, all of which handle a specific section of the genetic algorithm and the project. Below is a list of the project structure and the responsibilities:

**Algorithm (folder)** - Responsible for internal algorithm classes. Handling of species, genomes, neural networks.
> * **GaController.gd** - This class is meant for handling project-level items, such as pausing running simulations or handling multiple simulations. 
    Unfortunately running multiple simulations with different parameters is currently not supported.
> * **Agent (folder)** - Holds classes which handle agents within the simulation
> > * **Agent.gd** - This class is responsible for handling the Agent of a genome, which is an interface-like class, for a genome to interact with the **body** (a custom implementation depending on the solution)
> > * **AgentController.gd** - This class is responsible for handling all of the Agents within the simulation, both dead and alive. 
> * **Environment (folder)** - This class holds global classes for helper methods, initial parameters, innovations.
> > * **Enums.gd** - holds global Enums
> > * **Innovations.gd** - Tracks and registers global innovations
> > * **Params.gd** - Parameters which are loaded and a .cfg file is created from.
> > * **Util.gd** - Global helper methods.
> * **Neural (folder)** - Neural network generators and data structures
> > * **Link.gd** - Data structure, which connects nodes within the Neural net.
> > * **NeuralGenerator.gd** - Responsible for generating neural networks for agents.
> > * **NeuralNet.gd** - Neural network builder, which processes information provided by the agents body.
> > * **Neuron.gd** - Data structure for points within the Neural net
> * **Species (folder)** - Classes for handling species
> > * **SpeciesController.gd** - This class is almost a main class of this library. It handles evaluating, spawning, filtering and killing species and their genomes.
> > * **Species.gd** - Class, which holds all genomes within a species and handles actions with a species object.
> > * **Genome.gd** - Class, which handles actions with a genome, such as creating a genome, mutating it or crossovers.






For information about the two demos, see the Demos section see: [Demos](https://github.com/stetera/rtneat_godot/wiki/About-the-Demos)
With Versions newer than 4.2.2, some code might have to be ported over to newer versions.