RESPONSE is a command that is issued by the server to listening clients containing progress information. This command will be issued periodically by the server to a client to notify them of the state of the solving process. Alternatively a client can make a [[POLL]] request to the server to ask for an immediate progress report.

A RESPONSE always contains one of three parameters, a PROGRESS or FINISHED object, or an ERROR string. That is, a RESPONSE has one of three forms:

```
{
   "RESPONSE" : {
      "PROGRESS" : {
         ...
      }
   }
}
#
```

```
{
   "RESPONSE" : {
      "FINISHED" : {
          ...
      }
   }
}
#
```
```
{
   "RESPONSE" : {
      "ERROR" : { "An error has occurred" }
   }
}
#
```

## Parameters

### PROGRESS Object

|           Parameter          | Purpose | Mandatory |
|------------------------------|---------|-----------|
| TIME_STARTED                 | UNIX timestamp of the time the solving was started. | yes |
| BEST_INDIVIDUAL_FITNESS      | The fitness of current best individual. | yes |
| BEST_INDIVIDUAL              | The bitstring of the best individual. | yes | 
| CURRENT_CHILD_FITNESS        | The fitness of the current proposed child. | yes |
| CURRENT_CHILD                | The bitstring of the current proposed child. | yes |
| NUM_VARIABLES                | The number of variables in the current problem. | yes |
| NUM_CLAUSES                  | The number of clauses in the current problem. | yes |
| TRUE_CLAUSES_BEST_INDIVIDUAL | The number of true clauses in the best found individual thus far. | yes |
| TRUE_CLAUSES_CURRENT_CHILD   | The number of true clauses in the latest propsed child. | yes |

### FINISHED Object

|      Parameter      | Purpose | Mandatory |
|---------------------|---------|-----------|
| SUCCESSFUL          | Whether a satisfiable assignment was found. | yes |     
| FITNESS             | The fitness of the most fit individual while solving. | yes |
| GENERATION          | The generation count. | yes |
| TIME_STARTED        | UNIX timestamp of time solving started. | yes |
| TIME_FINISHED       | UNIX timestamp of the time solving stopped. | yes |
| INDIVIDUAL          | Best individual found during solving. | yes |