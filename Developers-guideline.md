## Developers guideline
This section it's to keep in mind that as a developers or collaborator will be necessary follow some rules to create an issue, task, subtask, request a new feature or any other request.
The authors and code owners will manage the tracking issues of project.

### Development
`Secure Banking Access Toolkit` components lives on [Github](https://github.com/SecureBankingAccessToolkit) as an Open Source Project.
The team members and contributors will work following the same review process.

- We need to keep master branch in a good shape, with all tests passing to keep the master branch in a releasable state.
- Breaking changes, new and experimental features must be gated behind a dedicated branch.
- All changes need to be reviewed and approved by a code owner before merge it, to ensure that the code to merge into master must be compatible with the latest stable release.
- A new Pull request it may contain additional features, but no breaking changes to be able to release new minor versions from master after merge it into master.

### Filling an issue
#### Table of issue forms
- https://github.com/SecureBankingAccessToolkit/SecureBankingAccessToolkit/issues/new/choose

| Name                    | Description                                                                                                 |
|-------------------------|-------------------------------------------------------------------------------------------------------------|
| Bug Report form         | Form to report a bug                                                                                        |
| Simple task report form | Form to create a simple task not related with an epic task                                                  |
| Feature request form    | Form to request a new feature                                                                               |
| Epic form               | Form to create an epic task (reserved for authors, code owners or project manager)                          |
| Subtask form            | Form to create subtasks to link it with an epic task (reserved for authors, code owners or project manager) |

#### Issues guideline
To create a new issue (using a form) you will need to keep in mind which kind of issue you want to create, following the below cases:
- If the issue is related with a bug found it in the software use `Bug Report Form` to report it.
- If the issue is related with a task to do it outside the sprint planing use `Simple task report form`.
- If the issue is related with a new feature request use `Feature request form`
> As a Developer or Collaborator you will not need used the forms `Epic form` or `Subtask form`, these forms are for directing, driving and managing the project. 

#### Pull request
_WORKING_: How create a PR
### Development workflow
_WORKING_ To explain which steps need to be happens before push a PR (prerequisites, branch name pattern, commands to run, tests to run... etc)
