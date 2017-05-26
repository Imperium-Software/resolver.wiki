On the 25th May 2017, the team met to discuss the proposed architecture of the project. After much deliberation, we agreed on a design that we believe fits the requirements of the project, as well as satisfying good software engineering principles (separation of concerns, high cohesion, low coupling). A diagram of this design can be viewed [here](example.com).

Some positive caveats to our current design include:

- Complete independency of interface and core functionality. Which in turn leads to:
    - Possibility of logically or geographically separating interface from running instance.
    - Ability to write and plug novel interfaces as a result of the minimal responsibility we allocate to interfaces.

---

The team later joined the SSFM meeting to discuss further details about the project.

- Dr. Gruner mentioned that our project should be integratable with the rest of their tool chain