# Implementation of a Genetic Local Search Algorithm for the Satisfiability (GASAT) Problem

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


## The Interface
TODO: Include annotated screenshots here, labelling each element of each unique screen of the interface

## SAT Solving
### Using the Interface
TODO: Explain the basics of submitting a SAT File
QUESTION: Should we include an explanation of the DIMACS format over here or earlier?

### Setting up and connecting to a server
TODO: Explain when this may be applicable and how to start the server (Possibly via SSH) and then how to connect to it via the user interface

TODO: Explain the command-line arguments here

IDEA: Include a basic command-line interface for querying progress of a server, eg. `./gasat ping localhost 6969`

### Using GASAT in an existing application
TODO: Walk a developer through the basics of plugging in the GASAT Python module in their code and how to use it. We should not go too in depth and should refer them to the API reference

## Frequently Asked Questions

**Why does my SAT problem take so long?**

It's an NP-complete problem - Deal with it. (Just kidding - We will brainstorm these together)