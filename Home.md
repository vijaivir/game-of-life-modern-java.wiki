Welcome to the game-of-life-modern-java wiki!

## Introduction 

The project we have chosen for this assignment is a Java implementation of Conway's Game of Life. As described by [playthegameoflife.com](https://playgameoflife.com/):
>The Game of Life is not your typical computer game. It is a cellular automaton, and was invented by Cambridge mathematician John Conway. 

Every cell (square block) can have one of two states, live or dead. There are three basic rules/operations:
1. Survival: Any live cell with 2 or 3 neighbours lives
2. Death: Any live cell with less than 2 neighbours dies (of under-population) or more than 3 neighbours dies (of over-population)
3. Births: Any dead cell with exactly 3 neighbours becomes alive

The program we selected implements this game. This program was found on Github and we chose this project as this project already had a build script and some tests made which we can utilize when creating our CI workflow. Additionally one of our group members has previous experience working on a Conway's Game of Life program.

## Migration to CI 
(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)

After setting up the CI workflow, our build kept failing due to a test not passing. This test was a browser acceptance test that utilized selenium to see if the correct page loads and if the browser can evolve. As this test was not failing when run outside of Github with the same code, we could conclude that the code was not the problem but that the problem had to do with our Github CI setup. By studying the error message given in the “Actions” tab of Github we were able to conclude this test was failing as there was no webdriver in our current Github workspace. A WebDriverManager library was added in the build.gradle dependencies and the BrowserAcceptanceTest.java to allow for the management of any webdriver needed in our selenium testing to be automated. However, the build and the same test kept failing despite our addition of the WebDriverManager. Once again we examined the error and came to the conclusion that there may be incompatibilities  with the firefox and selenium versions so we changed the webdriver used to chrome, making sure to run it headless (without a visual browser window), and both the build and test passed.

## CI Workflows
(Explain the CI workflows you have set up.)

## CI Change Scenario 
(describe a sample scenario with screen shots that shows the CI workflows at work)

## Team work log 
| Member(s) | Task                                           | Time Spent (hrs) |
| --------- | ---------------------------------------------- | -----------------|
| Karen     | Drafted Introduction section of wiki Home page | 0.25             |
| Karen     | Worked on build challenges/failing test        | 2.0              |
| Karen     | Wrote Migration to CI section of wiki Home page| 0.5              |