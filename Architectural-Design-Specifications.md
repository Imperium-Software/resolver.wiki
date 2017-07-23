# Architectural Design Specifications

## 1. Description of the Type of System and Subsystem(s)

## 2. Description of the Architectural Design Pattern/Style(s)

[Deployment/Package Digram complementing above discussion goes here]

### Client-Server

The fundamental architectural style of the relationship between our user-interface and the GA core is the client-server architecture. In this particular design, the interface is the client, and the core is the server. This has the following positive consequences:

- Many interfaces may observe a single SAT solving instance.
- The interface and solving can occur on separate physical machines.
- There is almost no coupling between interface and main solving logic, and a hypothetical new interface need only conform to the DSL that we have formally specified over standard network protocols.

## 3. Other Diagrams

[Class Diagrams] 
[Description of the Design Patterns among and within classes]

[Sequence Diagram of GA Loop]

[Other Diagrams]

## 4. User Interface Design

[Screen-Mocks with descriptions go here]

## 5. Software Design Principles (Chapter 6 Textbook)

### Separation of Concerns 

In our architectural design of the system, we have incorporated separation of concerns by splitting code in explicit modules, grouped by general function. Internal to the modules, our methods have been designed to be largely independent of another, and are often static, needing only the information that is passed as direct parameters. 

## 6. Technology Choices