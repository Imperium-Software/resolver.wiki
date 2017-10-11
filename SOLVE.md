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

| Parameter | Purpose | Mandatory |
|-----------|---------|-----------|
