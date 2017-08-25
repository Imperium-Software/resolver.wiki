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
TODO: setup instructions for potential 'Playground' feature.

## SAT Solving (Using the system)

### The Interface
TODO: Include annotated screenshots here, labelling each element of each unique screen of the interface

### Using the Interface
TODO: Explain the basics of submitting a SAT File
QUESTION: Should we include an explanation of the DIMACS format over here or earlier?

### Using GASAT in an existing application
TODO: Walk a developer through the basics of plugging in the GASAT Python module in their code and how to use it. We should not go too in depth and should refer them to the API reference

An easy to use application programmers interface is exposed by Resolver. This is tailored for the use case where a developer wishes to use a SAT solver within his/her own Python project.
The first step is to install 

## Troubleshooting

### Frequently Asked Questions

**Why does my SAT problem take so long?**

**Why do I get a "Command not found: *python*" or "*python* is not recognized as an internal or external command" error even though Python is installed?**

It is very likely that the directory containing the Python binaries is not on your PATH. For more information on how to fix this, see the Python documentation on [setting environment variables](https://docs.python.org/3/using/windows.html#setting-envvars)

**How can I contribute to Resolver?**

The source code is made available completely free of charge under the MIT license. The two main languages used in the project are Python and JavaScript, so you should familiarize yourself with either of these. The latest source code can be downloaded on the [Releases](https://github.com/Imperium-Software/resolver/releases) page or for bleeding-edge changes, the GitHub repo can be cloned. If you need help contributing via the Git version control system (VCS), please consult [this Git tutorial](https://git-scm.com/docs/gittutorial)