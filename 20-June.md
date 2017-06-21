Our sprint meeting occurred on 20 June. Following the previous sprint meeting, we discussed the work we set out to do and progress that was made. In summary:

**Server**: Implemented base server and started specification of DSL

**GA**: Benchmarked bit vector libraries and implemented Individual facade and core GA functions

**Interface**: 2 designs were created and presented

We discussed communication between client and server and Craig and Regan proposed using a DSL. As a team we discussed what communication is necessary and commands that could be implemented. We also discussed the possibility of setting up a JSON schema for each command. The commands discussed are listed below:

 - SOLVE: The initial request sent to the server from the client to initiate a SAT solving session. This may include information about whether the solving should happen locally or remotely and either the file path or file contents as well as all necessary parameters as configured in the interface
 - RESPONSE: Used by the server to give progress updates to the client, possibly including information such as the best solution found so far, it's fitness function and the number of generations elapsed. Will also be used for sending the final result
 - POLL: Useful for when using a protocol that does not support push/pull and serves the purpose of eliciting a RESPONSE from the server

We were presented 2 potential user interface designs by Ernst and the team seemed happy with both, but leaned more towards one as it looked more professional. We also looked into front-end frameworks that could be used to create the interface and the two main frameworks mentioned were React.js and Vue.js.

The sprint meeting was concluded by setting goals for this sprint, as outlined below:

**General**
 - Add to documentation
    - Input parameters (Dewald)
    - General additions
 - Domain Specific Language (DSL) Specification (Craig)

**GA**
 - Implement 3 crossover operators
    - F&F
    - CCTM
    - CC
 - Change `sat()` to support undefined bits (Vignesh)
 - Change allocate to assign either X(i) or Y(i) to Z(i) if undefined (Regan)

**Interface**
 - Decide on front-end framework (Everyone implement hello world):
    - React.js
    - Vue.js
    - Any other suggestions welcome

**Interface and server**
 - Get basic client-server communication working
    - Client: Send SOLVE and receive RESPONSE
    - Server: Receive SOLVE and send RESPONSE

Directly after the sprint meeting we started our first pair programming meeting to work on implementation of the crossover operators. We all sat together and made suggestions as Regan was driving. We only managed to finish implementation of the CC crossover operator, but agreed to make use of Google Hangouts during the holiday for pair programming as it allows for screen sharing in calls.