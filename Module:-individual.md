> Note: in order to run this code you will need to install the BitVector and
bitarray libraries using pip.

# Constants

The module defines two constants to discern between the current main implementations:

- `BIT_VECTOR` - implementation [BitVector](https://engineering.purdue.edu/kak/dist/BitVector-3.4.7.html)
- `BIT_ARRAY` - implementation [bitarray](https://pypi.python.org/pypi/bitarray/)

Any time you need to refer to these constants (to specify or check the
implementation for an individual) you can simply use:

```python
individual.BIT_VECTOR # 0
individual.BIT_ARRAY # 1
```

# Classes

## Individual

This class creates an interface/abstraction to two underlying implementations.

- `individual(length, method)` - constructor. Returns an individual of `length` using implementation `method`.
- `get(b)` - returns the bit at position b (i.e either 0 or 1)
- `set(b,v)` - sets the bit at position b to value v
- `flip(b)` - flips the bit at position b.

I have also ensured that an individual will appear the same when printed
regardless of implementation.

```python
ind = individual(5, individual.BIT_VECTOR)
# 10110

ind.get(2)
# returns 1

ind.set(1,1)
# returns nothing. Is now 11110

ind.flip(3)
# returns nothing. Is now 11100
```

Any call that is out of range will simply return `None`, and therefore appear
to have no effect.

## Factory

This is a wrapper class for creating arrays of individuals. The class has only
one method:

- `create(length, method, amount)` - creates an array of size `amount`, of individuals of length `length` using the implementation `method`.

```python
from individual import factory

factory = factory()

# create an array of 10 individuals, of length 5, with implementation BitVector

array = factory.create(5, individual.BIT_VECTOR, 10)

```

# Tests

I have written a series of unit-test tests in a file called `test_individual.py`. All tests might eventually be collected into a single source file, but this has not been done yet.