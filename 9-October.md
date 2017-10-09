# Goals achieved

- BitVector has been removed as a dependency.
- utilities and extraneous files were moved to another repository, namely `resolver-utilities` and `bitvector-benchmarks`
- the weight function was fixed and merged into `working`
- we have a single entry-point into the program, via a shell script. 
- server emits clauses rather than individuals.

# Goals missed

- SOFL

# Important Talking Points

- the road to Beta Ursae (new release this evening?).
- article for external website, to copy or not to copy?
   - vote is yes, but add very obvious credit.

# Goals for Next Sprint

- playground/external website
  - Basic solver with limited functionality
  - Style changes: Blue header, red/orange line below header and off-white background
- brainstorming videos (in this week)
- release Beta Ursae (very near future)
- fix tests
- interface JavaScript debugging
  - The interface does not refresh well
  - Stop button is still there once solving completes
- Get rid of index.rst in the repository (It is the home page of the documentation but should preferably be moved somewhere more appropriate)
- Fix visualisations - Layout issues with them overlapping
  - It was suggested that the Setup accordian should be moved to a slide-in sidebar
- Add a copy-to-clipboard button to the solution field
  - Perhaps allow exporting to a file as well
- Do more peer reviews on the code
- Submit a list of the resources we need for the demo
  - Multiplug, extension cable and a monitor?
- Perhaps design a flyer/posted using graphics made for the animations
- Finish SOFL
- Meet with Prof Gruner and Nils
- need to fix `__init__.py`