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
  - System Overview
- System Configuration
  - Required Dependencies
  - Optional Dependencies
- Installation
- Getting Started
  - Preparing the Input
- SAT Solving
  - Using the Interface
  - About the Parameters
  - Running Resolver from the Command-Line
  - Setting Up and Connecting to a Server
  - Using Resolver in an Existing Application
- Troubleshooting
  - Frequently Asked Questions

## Introduction

### System Overview
Resolver is a software application that will determine whether a given input boolean formula is satisfiable. Satisfiability implies finding an assignment of boolean ('true' or 'false') values to the variables of the formula, that will result in the formula evaluating to 'true'. The purpose of the program is for it to be integrated into the tool-chain of the Software Specifications and Formal Methods (SSFM) Research Group and thereby replacing the SAT solver currently being used (SAT4J). The applications of the software include the solving of complex problems in classical planning, automatic theorem proving and hardware and software verification.

## System Configuration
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

## SAT Solving (Using the System)

### Using the Interface

![Setup Section of Resolver](images/setup.png "Setup Section")
The above image shows the setup section of the interface. Each of the labeled components are described below:
  1. Once this accordion is opened, the input formula can be specified in two ways: Either from a file or by pasting from your clipboard
  2. This section contains the inputs for some of the hyper-parameters. These are discussed in more detail later
  3. This button opens a dialog with more hyper-parameters aimed at advanced users. Usually the default values will suffice
  4. The moment of truth: Once this button is clicked, the solving starts

![Advanced Settings Section of Resolver](images/advanced-settings.png "Advanced Settings")

The Advanced Settings dialog is shown above. The parameters that can be specified here and in the standard Setup section are described in more details in the section About the Parameters.

### About the Parameters
The genetic algorithm contains many parameters and it may be difficult to decide on values for these. Below, the parameters are described and the default values (If any) are listed:

| Parameter Name       | Description           | Default  |
| ------------------- |-------------| -----:|
| Formula             | A list of tuples where the tuples represent clauses and the elements of the tuples, integers, represent variables |  |
| Number of Clauses   | The number of clauses in the formula |  |
| Number of Variables | The number of variables in the formula |  |
| Maximum Generations     | The maximum number of generations that the genetic algorithm should run | 1000 |
| Population Size     | The amount of individuals/genomes to be used throughout the algorithm | 100 |
| Sub-Population Size | The number of elite individuals to be selected as candidates for producing offspring | 15 |
| Crossover Operator  | The crossover operator to be used. Needs to be 0 for corrective clause, 1 for corrective clause with truth maintenance and 2 for Fluerent & Ferland | 0 |
| Tabu List Length    | The length of the tabu list for avoiding the flipping of a bit back and forth | 10% of the number of variables |
| Maximum Flips            | The maximum number of flips to be made during tabu search | 10000 |
| RVCF?          | A boolean specifying whether the refinement of variable choice to flip (RVCF) is used in the tabu search | False |
| Diversification?  | Specifies whether the tabu search should be enhanced with diversification | False |
| Max False           | Only used if is_diversification is True. The number of times a clause can appear false before being forced to be true | 5 |
| Recursion Count                 | Only used if is_diversification is True. Maximum number of times false clauses can recursively be forced to true | 10 |
| Flip Constraint                   | Only used if is_diversification is True. The number of iterations a variable can't be flipped after having been flipped | 10% of the number of variables |
| Bitstring Implementation              | The underlying representation to be used for the bit strings. Must be either None, 0 (For [BitVector](https://pypi.python.org/pypi/BitVector/3.4.7)) or 1 (For [bitarray](https://pypi.python.org/pypi/bitarray)) | None |

### Running Resolver from the Command-Line

There is a one-to-one correspondance between the parameters of the genetic algorithm and the command-line arguments. To run Resolver from the command-line, execute:

`python SATSolver/SATController.py <args>`

Where *\<args\>* is any of the following flags (Usually followed by a value):

| Command-Line Argument       | GA Parameter |
| ------------------- |-------------|
| --file \<filename\>            | Formula |
| --max-generations \<x\>     | Maximum Generations |
| --population-size \<x\>    | Population Size |
| --sub-population-size \<x\> | Sub-Population Size |
| --crossover-operator \<x\>  | Crossover Operator |
| --tabu-list-length \<x\>    | Tabu List Length |
| --max-flip \<x\>           | Maximum Flips |
| --rvcf             | RVCF?  |
| --diversification  | Diversification? |
| --max-false \<x\>          | Max False |
| --rec \<x\>                | Recursion Count |
| -k \<x\>                 | Flip Constraint |
| --method \<x\>             | Bitstring Implementation |


### Setting Up and Connecting to a Server
In certain contexts, it may be suitable to set up the solver on a server so that it can be managed remotely. This may be the case if you are working on extremely large problems or if you have a high-performance computer you do not have physical access to. The process of starting the server is much like running Resolver from the command-line, but requires an additional command-line arguments, `--port`, which specifies which port the server should listen on.

To connect to the server, start the user interface on your computer, and navigate to **Settings** as below:

![Navigation Menu of Resolver](images/navigation.png "Navigation Menu")

In this Settings menu, you can then specify the IP address and port number of the server where you had run the Resolver server daemon:

![Settings Page of Resolver](images/settings.png "Settings Page")

### Using Resolver in an Existing Application
An easy-to-use application programmers interface is exposed by Resolver. This is tailored for the use case where a developer wishes to use a SAT solver within his/her own Python project.
The first step is to install the Resolver Python package. This can currently only be done by downloading the latest release and then executing the command `python setup.py install` in the root directory of the project.

Once installed, the package can be imported for use in existing source files using:

`import Resolver`

At the heart of the solver is the genetic algorithm (GA). An instance of this can be made using:

`solver = Resolver.GA(...)`

Where the `...` is replaced by arguments. These arguments can be specified in the order below or by using named arguments in any order. Arguments with a default value do not have to be specified.

| Argument Name       | GA Parameter |
| ------------------- |-------------|
| formula             | Formula |
| number_of_clauses   | Number of Clauses |
| number_of_variables | Number of Variables |
| max_generations     | Maximum Generations |
| population_size     | Population Size |
| sub_population_size | Sub-Population Size |
| crossover_operator  | Crossover Operator |
| tabu_list_length    | Tabu List Length |
| max_flip            | Maximum Flips |
| is_rvcf             | RVCF?  |
| is_diversification  | Diversification? |
| max_false           | Max False |
| rec                 | Recursion Count |
| k                   | Flip Constraint |
| method              | Bitstring Implementation |

Finally, the solving can be initiated by calling `solver.gasat()`. This should be run on a separate thread. Once complete, either a satisfying assignment will be returned or the best partial assignment if no solution was found.

For more information on using the Resolver API, the [API Reference](#) should be consulted.

## Troubleshooting

### Frequently Asked Questions

**Why does my SAT problem take so long?**

**Why do I get a "Command not found: *python*" or "*python* is not recognized as an internal or external command" error even though Python is installed?**

It is very likely that the directory containing the Python binaries is not on your PATH. For more information on how to fix this, see the Python documentation on [setting environment variables](https://docs.python.org/3/using/windows.html#setting-envvars)

**How can I contribute to Resolver?**

The source code is made available completely free of charge under the MIT license. The two main languages used in the project are Python and JavaScript, so you should familiarize yourself with either of these. The latest source code can be downloaded on the [Releases](https://github.com/Imperium-Software/resolver/releases) page or for bleeding-edge changes, the GitHub repo can be cloned. If you need help contributing via the Git version control system (VCS), please consult [this Git tutorial](https://git-scm.com/docs/gittutorial)