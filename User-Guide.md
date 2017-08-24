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
- Dr Nils Timm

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

## Installation
TODO: Once deployed.

## System Configuration
### Setting up and connecting to a server
TODO: Explain when this may be applicable and how to start the server (Possibly via SSH) and then how to connect to it via the user interface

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

## Troubleshooting

### Frequently Asked Questions

**Why does my SAT problem take so long?**

It's an NP-complete problem - Deal with it. (Just kidding - We will brainstorm these together)