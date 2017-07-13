Vignesh implemented:
---
1)The standard-tabu-choose function
    

        """
        def standard_tabu_choose(self, assignment, best_assignment):
        Choose function for the tabu search. The best move (flips of value of an assignment) is chosen i.e.
        it is the best gain in flip and if it is not a tabu configuration.
        :param assignment: A particular individual (assignment of atoms).
        :param best_assignment: The current best assignment during execution of the standard_tabu function.
        :return: A position (index) in the assignment due to which maximum gain is obtained.
        """
**Note:**
1. Implemented according to algorithm 7. 
2. The tabu list is a member variable of the genetic algorithm and so I have not added it as a parameter.
3. I had to change standard_tabu function: the call **choose_function(individual_in)** is changed to **choose_function(individual_in, best)**.

---

2)The ga-loop

---