We had an official demonstration with the SSFM group. The client was happy with the interface and with the execution of the tool on correct examples. A use case we had overlooked was discovered and there was plenty of discussion on optimisations that could be made and other enhancements. The following main points were made:

- We should show the best solution found thus far
   - A good idea is to find a graphical representation of an individual and show this to the user as it improves
- We should also show a flip rate (An average number of flips per generation)
- Vignesh mentioned the initial population might not be diverse enough
- We need to test antimonies such as A ^ ~A
- Prof Gruner requested that we include his methodological overview diagram in the second slide of our presentation
- A few performance optimisations were suggested:
   - Add a hash table from variables to clauses so that we can go back and forth between the two. If an assignment changes, we then only need to re-evaluate the clauses it occurs in and update the fitness accordingly
   - Whenever we set a bit to 1, we immediately know that all clauses it occurs in are satisfiable and do not need to be checked