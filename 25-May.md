On the 25th May 2017, the team met to discuss the proposed architecture of the project. After much deliberation, we agreed on a design that we believe fits the requirements of the project, as well as satisfying good software engineering principles (separation of concerns, high cohesion, low coupling). A diagram of this design can be viewed [here](example.com).

Some positive caveats to our current design include:

- Complete independency of interface and core functionality. Which in turn leads to:
    - Possibility of logically or geographically separating interface from running instance.
    - Ability to write and plug novel interfaces as a result of the minimal responsibility we allocate to interfaces.

---

The team later joined the SSFM meeting to discuss further details about the project.

- Dr. Gruner mentioned that our project should be integratable with the rest of their tool chain
- GASAT will act as our spec.
- An updated fitness function for the genetic algorithm would be provided in pseudocode. This algorithm forms part of our design specification.
    - This fitness function will have to have its crossover element fine tuned.
    - It must also take the borderlines of each section of the chromosome into account.
        - Pre-calculate the breaks of the elements within the chromosome.
        - These elements include: 1) System to be checked 2) Property to be checked 3) Formula representation(?)
    - We should have a bit flipping parameter that alters the likelihood of a bit being mutated.
    - We will be using a genetic algorithm known as GASAT
        - The dumbed down version of this algorithm is known as FlipGA
        - We will be using a bit-string to represent our boolean formula where every bit string represents an atom
        - The bit-string may be partitioned so that every partition represents a part of the problem (Eg. The system being verified, the property we are checking and other information that may be necessary, such as auxiliary variables that are introduced)
        - There will be no copies of bits in the string.
        - We should take into account the frequency of atoms to enhance the functionality of the bit-flipping probability and its effect on the solution space.
- Once our code is implemented we should test our results against provided research paper and its provided algorithms.
- We should implement Taboo Searching so the system is able to backtrack if evolutionary bottleneck occurs. i.e track history.
        - So improved GA embedded in taboo search.
- if there is time it would be nice to also evolve fitness function
        - simulate akneeling(?)
- Neither Cluster nor paralization is required.
- Tool chain consists of Java programs.