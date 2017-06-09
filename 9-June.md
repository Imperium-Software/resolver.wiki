Today we met as a group to discuss implementation details and project organisation. We decided that we will program in Python for this project, we will therefore use the PEP8 standard that is automatically enforced in IDE's like PyCharms and external tools like PyLint. Python was chosen on the following merits:

- functions as first class objects
- simple, concise syntax
- native server libraries

We talked about documentation. Specifically, we talked about the importance of the SOFL documentation that the client has asked for. We will focus on the SRS document for now, and grow the SOFL documentation organically as we become more familiar with the SOFL method.

We talked about representation of the individuals in the GA. There are a number of Python libraries that add bit-vectors as a language construct, which would be an efficient way to represent our individuals. These libraries will be benchmarked for performance and chosen on merit for use in the project.

We talked about the user interface. We raised some features that would be beneficial in a hypothetical interface, namely:

- main page
- playground
- application settings

We talked about branching conventions in our Git repository.

We talked about the cycle length for our agile project management, and agreed (for the time being) on 2 weeks. We also allocated teams for the sub-tasks of the project, as follows:

- **Interface** - Ernst
- **GA** - Dewald and Vignesh
- **Server** - Craig and Regan

We finished by allocating tasks for the next sprint/cycle by team:

- **ALL MEMBERS**:
    - add to documentation (SRS)
    - more domain modeling
    - get in contact with Matthias to ask for help with SOFL
- **GA**
    - Benchmark libraries
- **Interface**
    - Design and prototypes in Electron
- **Server**
    - Make minimal base-server