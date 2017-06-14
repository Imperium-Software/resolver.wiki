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

## individual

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

## factory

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

You can run a series of tests I have written (to mostly prove correctness of
methods) by invoking the "main" method of the module by running it directly.
Primarily this will demonstrate that all constructors and methods work as
expected, and that the two implementations are completely abstracted and both
work equivelently for the same operations:

```
python individual.py
```

All tests should pass, and print the following:

```

Testing implementation : BitVector
With data: 011010100
  Testing get
    get(4) == 1 => pass
    get(7) == 0 => pass
    get(9) == None => pass

  Testing set
    set(2,1) => pass
    set(6,0) => pass
    set(5,1) => pass

  Testing flip
    flip(0) => pass
    flip(7) => pass
    flip(3) => pass

Testing implementation : bitarray
With data: 011010100
  Testing get
    get(4) == 1 => pass
    get(7) == 0 => pass
    get(9) == None => pass

  Testing set
    set(2,1) => pass
    set(6,0) => pass
    set(5,1) => pass

  Testing flip
    flip(0) => pass
    flip(7) => pass
    flip(3) => pass

----------------------
Passed all tests.

```