This is the command sent to the server from a client when a new SAT problem is ready to be solved. Parameters that are omitted are replaced by logical defaults when decoded at the server.

An example SOLVE command might look as follows:

```json
{
  "SOLVE" : {
     "tabu_list_length": 10,
     "max_false": 5,
     "rec": 5,
     "k": 5,
     "max_flip": 5,
     "population_size": 50, 
     "sub_population_size": 5,
     "raw_input": "<cnf_string>"
  }
}
#
```

## Parameters

|     Parameter          | Purpose | Mandatory |
|------------------------|---------|-----------|
| raw_input       |  The DIMACS problem source. | yes |
| tabu_list_length|  The length of the tabu list. | yes |
| max_false       |  The number of times a clause must appear "false" to be deemed as a "stumble clause".  | yes |
| rec             |  The recursion count of corrective clause. | yes |
| k               | How many iterations an atom in a stumble-clause is prevented from flipping. | yes |
| population_size | The size of the population of individuals. | no |
| sub_population_size | The size of sub-pool of the population that is used during cross-over.| no |
| crossover_operator | The operator algorithm to be used. | no |
| max_flip | The number of times an atom is prevented from flipping in Truth Maintenence. | no |
| max_generations | The maximum number of generations for this solve. | no |
| is_rvcf | Whether the rvcf mechanism is used.  | no |
| is_diversification | Whether the diversification mechanism is used. | no |