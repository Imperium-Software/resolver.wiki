We met for our regular sprint meeting.

# Regarding progress made in the previous sprint

We achieved four of our main goals in the previous sprint, namely:

- The server now emits actual bit-strings for the current best individual, and the newest child.
- The interface now generates circular visualisations for the aforementioned data. 
- Dewald and Ernst performed extensive code reviews and changes, including:
    - refactoring of Diversification.
    - removal of "defined" logic, which is now handled implicitly.
    - `sat_crossover` has been removed.
    - logical errors in the cross-overs have been corrected.
    - optimisations to `evaluate`
- Craig added a stop-command to the interface, which stops any solving instances and sends the best individual from that solving-process so far.

# Regarding goals for the next sprint

We expressed the following goals for the next sprint:

- The changes made by Ernst and Dewald should be reviewed, and if confirmed correct, pull these changes into the working branch.
- The server should emit the *clauses* of the best individual and newest child, rather than their bitstrings, such that the visualisation can more accurately capture the distance from a solution.
- Remove the choice of underlying implementation, which encapsulates a sub-goal:
    - decide on the implementation to use.
- Perform more code reviews, which requires:
    - Compiling prioritised lists of review-able code
- Start compiling a list of items to go into Playground.
- Clean-up the interface.
- Add the server command `POLL`.

# Other Notes

- Dewald mentioned the PyCharm compare feature, which will allow us to easily compare the changes he recently made.
- SOFL has been postponed to the week-long recess.