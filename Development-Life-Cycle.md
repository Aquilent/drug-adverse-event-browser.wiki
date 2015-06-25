1. A `User Story` is assigned to a `Developer`.

2. The `Developer` make changes to PHP code, CSS and JavaScript to a local git clone of the `integration branch` and tests these changes on her local system. 

3. Once the `Developer` completes her testing, she:
    1. `commits` code to her local git-clone providing the `User Story Id` in the commit description code to link the changes to the `User Story`
    2. `Pushes` her local commits to the GitHub `integration branch`

4. Once one (1) or more developers have commited changes, the Jenkins `"Deploy to Integration"` job on the Continuous Integration host `pulls` the code from the GitHub `integration branch` and:
    1. Runs all unit tests
    2. If _any test fails_, changes must be made to fix the issue. The process `returns to step 1`.
    3. If _all tests succeed_, the job `deploys` the changes into the hosted `Integration environment`.

5. The `Developers` that have committed changes `verify their changes` in the hosted `Integration environment` (where the changes are now deployed).
    1. If a _defect is found_, the developer will need to make the necessary changes, and the process `returns to step 1`.
    2. If the changes `work as expected`, the `Developers` mark the associated `User Story` as resolved.

6. Once (a significant subset of) the changes for the `next planned release` have been made and tested in the hosted Integration environment, a DevOps engineer `merges` all of the changed associated with 'Resolved' stories from the `integration` branch into the `test` branch.

6. The `DevOps engineer` now triggers the "Deploy to Test" job in Jenkins. This `pulls` the code from the GitHub `test branch` and:
    1. Runs all unit tests
    2. If _any test fails_, changes must be made to fix the issue. The process `returns to step 1`.
    3. If _all tests succeed_, the job `deploys` the changes into the hosted `Test environment`.

7. The `User Stories` associated with resolved User Stories now deployed in the hosted Test environment are assigned to Testers.

8. Testers perform the `Test Cases` linked to the User Story
    1. If the test steps `fail` in any way,  the `Tester` creates a `Bug`
    2. If the test steps `succeed`, the `Tester` marks the `User Story` as `Verified`

9. Any new `Bug` is evaluated, the `Bug` is assigned to a `Developer` and the process returns to step 1.

10. Once all `User Stories` planned for the release in the current sprint are marked as `Verified`, a DevOps engineer `merges` all of the changed associated with `Verified` stories from the `test` branch into the `master` branch.

11. The `DevOps engineer` now triggers the `"Deploy to Production"` job in Jenkins. This `pulls` the code from the GitHub `master branch` and deploys the changes to the hosted `Production environment`.

12. The associated `User Stories` are marked `Closed`