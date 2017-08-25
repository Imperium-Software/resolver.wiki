# Project Name: Resolver
# Team Name: Imperium
# Description: Implementation of a Genetic Local Search Algorithm for the Satisfiability (GASAT) Problem

## Software Developers
- Dewald de Jager
- Craig van Heerden
- Regan Koopmans
- Vignesh Iyer
- Ernst Eksteen

## Project Owners
- Prof. Stefan Gruner
- Dr. Nils Timm

# Table of Contents

- Introduction
- The Interface
- SAT Solving
  - Using the interface
  - Setting up and connecting to a server
  - Using GASAT in an existing application
- Frequently Asked Questions

## Introduction

### System Overview
Resolver is a software application that will determine whether a given input boolean formula is satisfiable. Satisfiability implies finding an assignment of boolean ('true' or 'false') values to the variables of the formula, that will result in the formula evaluating to 'true'. The purpose of the program is for it to be integrated into the tool-chain of the Software Specifications and Formal Methods (SSFM) Research Group and thereby replacing the SAT solver currently being used (SAT4J). The applications of the software include the solving of complex problems in classical planning, automatic theorem proving and hardware and software verification.

## System Configuration
### Setting up and connecting to a server
TODO: Explain when this may be applicable and how to start the server (Possibly via SSH) and then how to connect to it via the user interface

Resolver can run on almost any operating system but has a few dependencies that are necessary for all the functionality to be available. These are listed below along with information on how to install them and verify that they are present:

#### Required Dependencies
If Python is already installed, the most important dependencies can easily be installed using the command `pip install -r dependencies.txt`

**Python 3**: To verify that Python 3 is installed you can type `python --version` in the command-line or verify its presence in Control Panel -> Programs and Features in Windows. If Python is not installed, it can be downloaded [here](https://www.python.org/downloads/). Make sure to download Python 3 and not Python 2!

**bitarray**: If you are not installing Resolver via pip, you need to install this package manually. This can be done with the command `pip install bitarray`

#### Optional Dependencies
The dependencies listed below are not essential but enable functionality that could greatly enhance your productivity and SAT experience:

**Node.js**: Required for the user interface. Can be verified with `node`. [Node.js can be downloaded here](https://nodejs.org/en/download/).

Once Node.js has been installed, the remaining dependencies can be installed by executing the command `npm install` in the `SATSolver/interface` directory.

## Installation
Resolver is currently only available via download from the [Releases](https://github.com/Imperium-Software/resolver/releases) page on the GitHub repository. This is to accommodate researchers, students and developers alike. In future, Resolved will be available via the pip package manager.
Resolver does not need to be explicitly installed but is portable and can be run from the command-line using the command:

`python SATSolver/SATController.py`

*NOTE: You must be in the root directory of the project*

TODO: Explain the command-line arguments here

IDEA: Include a basic command-line interface for querying progress of a server, eg. `./gasat ping localhost 6969`

## Getting Started

Once you have installed all the dependencies and have launched Resolver, you will be presented with the below interface. This is the main screen of Resolver and is probably where you will be spending the most of your time. We give a quick overview of the different components of the interface to get you started and defer an in-depth discussion for the SAT Solving section of this guide.

![Main Screen of Resolver](images/dashboard.png "Main Screen")

  1. This is the menu button and opens a navigation bar, allowing you to navigate between different parts of the application
  2. This is an accordion that opens up once clicked on. In this tab you can specify many options and start the SAT solving
  3. A command line preview is shown here - This has verbose output and helps you keep track of progress in great detail
  4. If anything happens to go wrong, you will be able to examine all errors here
  5. This is a graph representing the progress of the solving
  6. The amount of time that the solver has been running. This section will not show if you haven't started solving yet
  7. A score of the best solution found so far. How this is calculated is dicussed later on but the lower it is, the better
  8. The number of generations that has elapsed. This will show you how long there still is to go (In the worst case)

### Preparing the input
Resolver currently only accepts input in DIMACS format. The good news is:

- Any propositional boolean formula can be written in conjunctive normal form (CNF), and therefore in the DIMACS format
- There are many [nice explanations of DIMACS](http://people.sc.fsu.edu/~jburkardt/data/cnf/cnf.html) available online
- Conversion from non-standard forms to CNF is done by a few scientific tools

## SAT Solving (Using the system)

### The Interface
TODO: Include annotated screenshots here, labelling each element of each unique screen of the interface

### Using the Interface
TODO: Explain the basics of submitting a SAT File
QUESTION: Should we include an explanation of the DIMACS format over here or earlier?

### Using GASAT in an existing application
An easy-to-use application programmers interface is exposed by Resolver. This is tailored for the use case where a developer wishes to use a SAT solver within his/her own Python project.
The first step is to install the Resolver Python package. This can currently only be done by downloading the latest release and then executing the command `python setup.py install` in the root directory of the project.

Once installed, the package can be imported for use in existing source files using:

`import Resolver`

At the heart of the solver is the genetic algorithm (GA). An instance of this can be made using:

`solver = Resolver.GA(...)`

Where the `...` is replaced by arguments. These arguments can be specified in the order below or by using named arguments in any order. Arguments with a default value do not have to be specified.

| Argument Name       | Description           | Default  |
| ------------------- |-------------| -----:|
| formula             | A list of tuples where the tuples represent clauses and the elements of the tuples, integers, represent variables |  |
| number_of_clauses   | The number of clauses in the formula |  |
| number_of_variables | The number of variables in the formula |  |
| max_generations     | The maximum number of generations that the genetic algorithm should run | 1000 |
| population_size     | The amount of individuals/genomes to be used throughout the algorithm | 100 |
| sub_population_size | The number of elite individuals to be selected as candidates for producing offspring | 15 |
| crossover_operator  | The crossover operator to be used. Needs to be 0 for corrective clause, 1 for corrective clause with truth maintenance and 2 for Fluerent & Ferland | 0 |
| tabu_list_length    | The length of the tabu list for avoiding the flipping of a bit back and forth |  |
| max_flip            | The maximum number of flips to be made during tabu search | 10000 |
| is_rvcf             | A boolean specifying whether the refinement of variable choice to flip (RVCF) is used in the tabu search | False |
| is_diversification  | Specifies whether the tabu search should be enhanced with diversification | False |
| max_false           | Only used if is_diversification is True. The number of times a clause can appear false before being forced to be true |  |
| rec                 | Only used if is_diversification is True. Maximum number of times false clauses can recursively be forced to true |  |
| k                   | Only used if is_diversification is True. The number of iterations a variable can't be flipped after having been flipped |  |
| method              | The underlying representation to be used for the bit strings. Must be either None, 0 (For [BitVector](https://pypi.python.org/pypi/BitVector/3.4.7)) or 1 (For [bitarray](https://pypi.python.org/pypi/bitarray)) | None |

Finally, the solving can be initiated by calling `solver.gasat()`. This should be run on a separate thread. Once complete, either a satisfying assignment will be returned or the best partial assignment if no solution was found.

For more information on using the Resolver API, the [API Reference](#) should be consulted.

## Troubleshooting

### Frequently Asked Questions

**Why does my SAT problem take so long?**

**Why do I get a "Command not found: *python*" or "*python* is not recognized as an internal or external command" error even though Python is installed?**

It is very likely that the directory containing the Python binaries is not on your PATH. For more information on how to fix this, see the Python documentation on [setting environment variables](https://docs.python.org/3/using/windows.html#setting-envvars)

**How can I contribute to Resolver?**

The source code is made available completely free of charge under the MIT license. The two main languages used in the project are Python and JavaScript, so you should familiarize yourself with either of these. The latest source code can be downloaded on the [Releases](https://github.com/Imperium-Software/resolver/releases) page or for bleeding-edge changes, the GitHub repo can be cloned. If you need help contributing via the Git version control system (VCS), please consult [this Git tutorial](https://git-scm.com/docs/gittutorial)