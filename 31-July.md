We met with Matthias and had our bi-weekly sprint meeting.

# Meeting with Matthias

Matthias was kind enough to spare time with us to clarify the SOFL method. The points raised include:

- We will take a "top-down" approach, in which we start with the GASAT algorithm, and deconstruct into sub-components, until we see fit (we anticipate only expanding one or two levels below the GASAT level).
- We will focus mainly on documenting the GA in this manner, since this is the only module we require to be rigorously mathematically correct (rather than instance tested). 
- We can use *draw.io* to collaboratively work on the diagrams, for which *draw.io* offers the ability to create custom blocks.

# Sprint Meeting

## Progress

We discussed the current progress of the project, which is summarised as follows:

- The SATController is now a Singleton, which resolves a circular dependency in the code.
- Server has been refactored to be more abstract, and makes no assumptions about the data being sent.
- Much of the GA has been refactored into SATController, which handles all I/O. This better expresses separation of concerns.
- Two arguments were added to the GA constructor, members are advised to be cognisant of the possibility of conflicts among the branches caused by this. 
- Massive testing efforts by all members, which continues through the next sprint.

## Goals

We stated our goals for the next sprint.

- Everyone should familiarise themselves with SOFL, and go through the ATM example in the book (the book can be found in the shared Google Drive folder `Capstone`, under the subdirectory `Recommended Books`).
- Regan and Ernst will meet later in the first week of August for planning the next phase of the interface.
- GA testing should be finished.
- Have the GA be able to solve a provided problem from the interface, which will require the collective efforts of all members.
- Client/Interface mocks will be drawn up for evaluating real Interface-Server functionality.
- Start focusing serious on user documentation. The command-line use-case is likely already documentable, and the interface use-case will become so in this sprint.