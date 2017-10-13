# Architectural Design Specifications

## 1. Description of the Type of System and Subsystem(s)

The core function, namely the Genetic Local Search Algorithm is part of a Transformational System. The user of the system is expected to specify/adjust various control parameters and the formula file as input for the the implementation of the Algorithm. This is followed a variety of time-intensive computations - a population of individuals representing possible assignments (candidate solutions) to the formula (problem), selection of parent individuals, application of crossover to produce offspring, tabu-search to improve the offspring and condition-based insertion of the offspring into the population. Many of the these procedures will be performed iteratively until the formula is satisfied or an upper-bound on the number of iterations is reached without a solution. During the processing, the user receives progress-based and statistically-based information from the system from the system, but the link is uni-directional (the user cannot communicate to the system during the processing). 

## 2. Description of the Architectural Design Pattern/Style(s)

![Deployment/Package Diagram](http://imgur.com/vzfblfC.png)

### Client-Server

The fundamental architectural style of the relationship between our user-interface and the GA core is the client-server architecture. In this particular design, the interface is the client, and the core is the server. This has the following positive consequences:

- Many interfaces may observe a single SAT solving instance.
- The interface and solving can occur on separate physical machines.
- There is almost no coupling between interface and main solving logic, and a hypothetical new interface need only conform to the DSL that we have formally specified over standard network protocols.

Sequence diagram that show how the server handles a message sent by a client:

![Sequence Diagram](http://i.imgur.com/a9JGk4O.png)

## 3. Other Diagrams

![Class Diagram](http://i.imgur.com/y9ZFKUF.png)

Patterns that feature in this design include:

- **Interpreter** - *RequestHandler* implements a decoder for small DSL.
- **Factory** - The class *Factory* is a Factory for the class Individual

## 4. User Interface Design

Here are a few designs that we feel capture the essence of what we require from a user interface.

![Main Screen of Resolver](images/dashboard.png "Main Screen")

![Setup Section of Resolver](images/setup.png "Setup Section")

![Advanced Settings Section of Resolver](images/advanced-settings.png "Advanced Settings")

![Navigation Menu of Resolver](images/navigation.png "Navigation Menu")

![Settings Page of Resolver](images/settings.png "Settings Page")

## 5. Software Design Principles (Chapter 6 Textbook)

### Separation of Concerns 

In our architectural design of the system, we have incorporated separation of concerns by splitting code in explicit modules, grouped by general function. Internal to the modules, our methods have been designed to be largely independent of another, and are often static, needing only the information that is passed as direct parameters. 

### Design for Change

The system has been designed to facilitate and adapt to anticipated changes - researchers using this tool may be inclined to add their own custom cross-over operators. The system will allow the seamless integration of these sub-routines with no apparent effect to the structure and flow of pre-existing algorithms.

### Low Coupling

The system design exhibits low coupling, particularly in the relationship between the interface and the core SAT functionality. The interface, by knowing only the simple shared DSL and making standard network calls, can take full advantage of the core features and receive all relevant information in return. Further, there is no specification on how this returning information is meant to be displayed. 

This outcomes together mean that it is incredibly easy to write and modify a novel interface, which might offer a greatly different perspective than the interface currently in development. This low coupling also has the consequence that the interface and the running SAT instance can be geographically separated, and running on disparately powerful machines. This opens up opportunities for running the SAT instance on a more powerful, remote machine, and having an interface monitor and interact with it over simple network calls.

### Simplicity

We have taking great care to make the system as simple as possible. Our project specifications, although comprehensive, has been vague at times. In these cases, we have always chosen the most simple interpretation of our instructions, to avoid convoluting what is essentially a very simple mathematical problem.

The architecture described in this paper is one that is minimally specific, while being precise enough to have well-defined partitioned responsibilities for modules and classes.


## 6. Non-Functional Requirements

### Availability
The server which hosts the logic of the Genetic Algorithm must be available to connect locally, in addition to being operational on a cluster, to cover the case where a user is unable to connect to the cluster. 

### Modifiability
The system must allow for structural changes in the code, particularly by means of implementing design patterns for easy modification to the GASAT algorithm without having to re-design the system.

### Extensibilty
New features and upgrades like the introduction of new custom cross-over operators must easily be added in the future.

### Usability
The system must be cater to the needs of both researchers and beginners by providing easy learnability and satisfaction in the user interface.

### Portability
The software should function uniformly across multiple architectures and operating systems.

### Correctness
The SAT Solver must fulfill the internal mathematical consistency properties
by application of the SOFL method for design.

### Reliability
The functioning of the SAT solver should not deteriorate as the input formula
becomes more complex.

## 7. Technology Choices

### Python Programming Language

Python is a dynamic interpreted language that focuses on clean code and productivity. Python is praised for it's brevity and ease of use. Python is also competitively perform-ant, and many of it's functions actually call pre-compiled C code and other C function bindings. We have decided to choose Python for the strengths mentioned before, and our natural appreciation of the programming language's affinity to work with data-science, artificial intelligence and scientific applications. 

### Travis CI

Travis CI is a continuous integration service that will allow us to automatically run our unit-tests when we push to our repository. This will also give us a current, self-updating list of the features that are confirmed working and those that are failing. This will be invaluable throughout the project. 

### Electron Framework

The Electron Framework is an application development framework for producing desktop applications using web technologies (HTML, CSS, JavaScript). This means that application developers have the full expressive power of HTML and CSS for marking-up user interface, and the vast library of publicly available JavaScript libraries for adding application behavior. Electron has the added benefit that it is cross-platform (Linux, Windows, macOS) by default, and requires minimal effort to port between platforms.