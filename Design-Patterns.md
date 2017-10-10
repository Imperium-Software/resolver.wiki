Below is a breakdown of the critical design patterns implemented in our project

# GRASP Patterns

## Creator

RequestHandler is a Creator. RequestHandler initiates the construction of the GA instance using information obtained through the server.  

## Controller



# Gang of Four Patterns

## Observer

SATController is an Observable class

## Factory

Individual offers a helper class, Factory, for the creation of populations of Individuals. 

## Singleton

SATController is a Singleton. This ensures that all modules (in particular GA and SATServer) in the running program have reference to the same SATController instance.