Ernst and Regan implemented the Standard Tabu function, which uses a new member variable `tabu` to store the current tabu list in a GA environment

Some concerns that were raised during the programming session include:
- It should be noted that algorithm 7 must be causes as to what it returns as the tabu Search can not handle negative infinity
- There is concern regarding how to handle the tabu list and where the check of the tabu list must account, within the selection choose function or within the tabu search.
- tabu selections must also be allowed if they result in the best evaluated return despite the tabu list.
- We must discuss how we will pass in the Diversity function and where it will be called in the standard tabu search or if a separate tabu search function will be called for it.

