Below is a breakdown of the critical design patterns implemented in our project

# GRASP Patterns

## Creator

RequestHandler is a Creator. RequestHandler initiates the construction of the GA instance using information obtained through the server.  

## Controller



# Gang of Four Patterns

## Observer

SATController is an Observable class from which interfaces can observe. These interface observers may attach at any point. Information regarding the state of solving is regularly pushed to the observers. 

## Factory

The individual modules defines a helper class, Factory, for the creation of populations of Individuals. Although a very simple class, it offers an established structured way to create sets of individuals, removing this responsibilty from any class that wishes to do this.  

## Singleton

SATController is a Singleton. This ensures that all modules (in particular GA and SATServer) in the running program have reference to the same SATController instance.