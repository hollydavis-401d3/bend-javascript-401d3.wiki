**Test Driven Development (TDD) Process**
- write your tests for the code to be written first and confirm that they are all failing (red) since the code doesn't exist yet
- write the code to align with passing the tests and confirm that it passes (green)
- apply DRY principles to the code to simplify it and make if more efficient (if needed)
- confirm that code is still passing tests after this refactor 

Continuous Integration (CI) tools like GitHub Actions or Travis-CI allow for the automation of code changes into a shared repository. These ongoing changes can then be automatically tested for functionality (and other parameters as required by the project) in order to quickly identify and address any issues. This then facilitates Continuous Deployment (CD) wherein a development team will release features and updates in quick cycles on a consistent basis which allows for more dynamic and user-responsive development.  