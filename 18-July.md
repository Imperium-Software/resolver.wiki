## Summary of Meeting

We all met for our bi-weekly sprint meeting. Vignesh implemented the main GA loop and refactored the parameters of functions into properties of the GA instance, which makes the code significantly cleaner. 

We collectively decided to use the native testing framework in Python, `unittest`. This testing framework seems to be sufficient for our needs, and has the added benefit that it reduces external dependencies over an alternative testing framework.

Craig started adding tests to the server module, and demonstrated how adding a test was trivially easy with the `Cntrl+Shift+T` shortcut in PyCharms. This immediately showed it's benefit, as we encountered a previously unknown bug in the server code, and we all collaborated to find the cause and solution of this issue.

Dewald proposed that we have a daily scrum stand-up, as described in literature [here](http://www.scrum-institute.org/Daily_Scrum_Meeting.php). All members agreed that such a meeting would be beneficial to the health of the project, since such a meeting will help us monitor more accurately how members are progressing with allocated tasks and broader project goals.

## Responsibilities for the next Sprint

Our main goal for the next sprint is to get the project to a presentable state for the demo of Friday the 28th of July. We therefore have the following goals:

- Add significantly to the SRS document, and to a new architectural document, focusing on informative diagrams [UPDATE: 19 July]: and description of architecture and design patterns used .
- Create a progress report that reflects on the teams technical and non-technical progress.
- Add tests to the code as extensively as is reasonable, and perhaps set up automated testing through continuous integration services like [TravisCI](https://travis-ci.org) and [CircleCI](https://circleci.com/)
- Prepare the code the documentation by adding descriptive docstrings to modules, classes and functions.

Members should observe the state of these goals, and contribute where they see fit. Any other preparation that can be make for the upcoming demo is also recommended.