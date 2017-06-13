Today the team for the GA sub-task (Along with Regan) had a meeting.

We discussed the results of benchmarking several Python libraries (Some with C implementations) for a bit vector data structure. We decided to use two of the libraries, namely [BitVector](https://pypi.python.org/pypi/BitVector/3.4.7) and [bitarray](https://pypi.python.org/pypi/bitarray/) libraries. We will be writing a wrapper for these two libraries implementing the Façade design pattern so that a simple interface can be used by the rest of the system. This wrapper will serve as our Individual class in the genetic algorithm and include the following:
 - Constructor takes length and initialises bits randomly
 - `get(b)`: Returns the boolean value of bit at bit b
 - `set(b, v)`: Sets bit b to value v
 - `flip(b)`: Flips bit b
 - fitness: An integer value of the Individual's fitness, used in sorting and for optimising `improvement()` calls

Furthermore, we identified three functions that are used often and may become bottlenecks in the performance, namely `sat()`, `eval()` and `improvement()`. We discussed the implementation of these functions as follows:

`sat()`
Takes an Individual and a tuple on integers (Clause) as arguments and returns a boolean value indicating whether the assignment represented by the individual satisfies the clause. We discussed traversing the tuple until an atom evaluates to true and returning true otherwise returning false if the end of the clause is reached. If an atom is negated, the corresponding bit is checked for a false value and vice versa.

`eval()`
Takes an Individual as argument and returns an integer indiciating the number of unsatisfiable clauses. This is done by calling `sat()` on each clause and adding to a counter if the clause is unsatisfiable. We also mentioned the possibility of optimising this in future by adding some sort of memory (Like a cache of recently seen positive atoms).

`improvement()`
Takes an Individual and the index of a bit as arguments and returns an integer indicating the difference in unsatisfiable clauses if bit i is flipped. We noted a discrepancy in the paper regarding the definition of `improvement()` and decided to swap the two terms in the formula so that it corresponds to what is said in the text.

The population is to be stored as a list of Individuals sorted by fitness. This allows efficient selection of sub-population P' using Python's list slicing. We also discussed deviating from the proposed replacement policy by replacing the individual with the worst fitness rather than the oldest individual in the population. We will talk to Christoph about this and hear what he suggests.

The formula to be solved is read in as a text file and is a CNF formula in DIMACS format (Visit https://fairmut3x.wordpress.com/2011/07/29/cnf-conjunctive-normal-form-dimacs-format-explained/ for a good explanation of the format). This formula is represented as a list of tuples, where each tuple is a clause. The number of atoms and number of clauses are made variables global to the GA, along with the formula.

Some example DIMACS files can be found on this website: http://people.sc.fsu.edu/~jburkardt/data/cnf/cnf.html

We proposed doing the following by Friday:
 - Regan implements the Individual class
 - Vignesh implements `sat()`, `eval()` and `improvement()`
 - Dewald implements parsing of input file and internal representation of the formula
 - The team as a whole continues with tasks allocated in the sprint meeting on 9 June