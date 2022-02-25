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

Another challenge we encountered was the classic 'main' vs 'master' issue when setting up branch protection.

## CI Workflows
(Explain the CI workflows you have set up.)
We have set up two workflows.

### [gradle.yml](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/master/.github/workflows/gradle.yml)
We have set up a workflow to run the existing build script on pull request or push to the master branch.
```yml
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]
```

The build script uses a Gradle Wrapper and requires Java 8 as a dependency. The `setup-java@v2` action was used to install the appropriate version.
```yml
    - name: Set up JDK 8
      uses: actions/setup-java@v2
      with:
        java-version: '8'
        distribution: 'temurin'
```

The `gradle-build-action` action was used to invoke the build. This both builds the project and runs the suite of 21 tests.
```yml
    - name: Build with Gradle
      uses: gradle/gradle-build-action@937999e9cc2425eddc7fd62d1053baf041147db7
      with:
        arguments: build
```

### [approval-workflow.yml](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/master/.github/workflows/approval-workflow.yml)
The second workflow adds an "approved" tag to pull requests upon passing review. This is done with the `pullreminders/label-when-approved-action` action.
```yml
    - name: Label when approved
      uses: pullreminders/label-when-approved-action@master
      env:
        APPROVALS: "1"
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        ADD_LABEL: "approved"
```

## CI Change Scenario 
(describe a sample scenario with screenshots that show the CI workflows at work)

Assume that a contributor wishes to propose some changes to `gradle.yml` by creating a new branch for the commit and starting a pull request. 

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/f845d035d2336fd03d6a501ba2e95bb24aa93349/screenshots/Screen%20Shot%202022-02-25%20at%206.55.21%20AM.png)

As soon as they submit the request, the Java CI with Gradle workflow is triggered and the build script is executed. 

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/f845d035d2336fd03d6a501ba2e95bb24aa93349/screenshots/Screen%20Shot%202022-02-25%20at%206.56.03%20AM.png)

A successful workflow run indicates that the proposed changes result in a successful build and the branch can be merged with `master`, following approval from a contributor as specified in the branch protection rule. 

![](https://github.com/realjaidhaliwal/game-of-life-modern-java/blob/f845d035d2336fd03d6a501ba2e95bb24aa93349/screenshots/Screen%20Shot%202022-02-25%20at%206.56.38%20AM.png)


## Team work log 
| Member(s) | Task                                                                | Time Spent (hrs) |
| --------- | ------------------------------------------------------------------- | ---------------- |
| Karen     | Drafted Introduction section of wiki Home page                      | 0.25             |
| Owen      | Created issues                                                      | 0.5              |
| Owen      | Created CI workflow for existing Gradle script, opened pull request | 1.5              |
| Jai       | Setup branch protection                                             |                  |
| Karen     | Configured webdriver test to run in GitHub workflow                 | 2.0              |
| Owen      | Created approval workflow and pull request                          | 0.5              |
| Karen     | Drafted Migration to CI section of wiki Home page                   | 0.5              |
| Owen      | Drafted CI Workflows section of wiki Home page                      | 0.5              |
| Jai       | Drafted CI Change Scenario section of wiki Home page                | 0.5              |