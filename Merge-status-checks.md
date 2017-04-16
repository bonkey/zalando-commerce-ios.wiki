GitHub merge checks to avoid merging bad quality code.

| Name | Description | Required? |
|---|---|---|
| **Buddybuild** | builds demo app and runs tests on multiple simulators | _no_ |
| **codebeat** | static analysis of code | _no_ |
| **codecov/patch** | code coverage in changes introduced in PR | _no_ |
| **codecov/project** | code coverage of the project after merge | yes |
| **continuous-integration/travis-ci/push** | runs tests on given branch/PR | yes |
| **continuous-integration/travis-ci/pr** | first merges with master, then runs tests | yes |
| **zappr** | 4-eyes principle with 👍 comments | yes |
| **zappr/pr/specification** | correct PR descriptions | yes |
| **zappr/pr/tasks** | checks [if there're open tasks in the PR](https://zappr.readthedocs.io/en/latest/setup/#pull-request-tasks)  | yes |

Configurable at [master branch configuration](../settings/branches/master) and [Webhooks & Services](../settings/hooks)

## References

* [Zappr](https://zappr.opensource.zalan.do) 
* [[Codecov]] 
* [[Codebeat]]
* [[Travis CI]]
* [[Buddybuild]] 

