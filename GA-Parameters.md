## General

**Maximum number of crossovers/generations**

Data Type: Integer

Restrictions: Must be > 1

Description: 


**Number of individuals**

Data Type: Integer

Restrictions: Must be > 0

Description: This is the size of the population at any given point in time


**Size of sub-population**

Data Type: Integer

Restrictions: Must be > 0 and <= the population size

Description: This specifies the number of individuals to be selected from the population as possible parents. Alternatively, this can be specified as a percentage instead

**Crossover operator**

Data Type: Integer (Enumerated type)

Restrictions: Must be in the range [0, 2]

Description: An enumerated type specifying the crossover operator to be used. The possible crossover operators are corrective clause crossover (0), corrective clause crossover with truth maintenance (1) and Fleurent & Ferland's crossover (2).

Default: 0

## Tabu Search
**Lambda**

Data Type: Integer

Restrictions: Must be > 0

Description: The tabu list length, ie. the number of iterations after which a move can be removed from the tabu list


**Maxflip**

Data Type: Integer

Restrictions: Must be > 0

Description: The maximum number of flips the tabu search can perform

**Tabu search reinforcements**

Data Type: Booleans

Restrictions: 

Description: Two boolean values representing the addition of the refinement of the variable choice to flip (RVCF) and diversification. 

Defaults: RVCF = true, Diversification = true


**MaxFalse**

Data Type: Integer

Restrictions: Must be > 0

Description: Only present if diversification = true. The number of times a stumble clause needs to appear before being forced to true


**Rec**

Data Type: Integer

Restrictions: Must be > 0

Description: Only present if diversification = true. The number of times the false clauses are recursively forced to true, creating new false clauses


**k**

Data Type: Integer

Restrictions: Must be > 0

Description: Only present if diversification = true. The number of flips necessary to pass before a variable can be flipped again
