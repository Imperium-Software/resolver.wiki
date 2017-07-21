Craig and Dewald met to discuss the DSL interpreter and request handler on the server-side as well as for a pair programming session to start the implementation of these. After discussing the architecture of this, we preliminarily decided on:

Having a main controller class that manages the server, the GA instance and the request handler. The interpreter will be contained within the request handler as we realised it is much simpler and more efficient than having it separate, given how small it is.

We made progress with the setting up of the above structure and set up a meeting for tomorrow again. We also discussed the various design patterns present in the project, as listed below:

## Design Patterns (Incomplete)

- Command: Our JSON objects
- Strategy: The GA
- Singleton: The GA
- Facade: The individual (BitVector and bitarray)