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

| Name                       | Description                                                                                               |
|----------------------------|-----------------------------------------------------------------------------------------------------------|
| Bug Report form            | Form to report a bug                                                                                      |
| Task report form           | To report an issue not related with an epic or an unplanned task                                          |
| Feature request form       | To request a new feature                                                                                  |
| Epic form                  | To create an epic (reserved for authors, code owners and project manager, you will need access to zenhub) |
| Subtask form               | To create the subtask to link it with an Epic (reserved for authors, code owners and project manager)     |
| Unplanned task Report form | Used to create issues found while working on a task                                                       |

#### Issues guideline
To create a new issue (using a form) you will need to keep in mind which kind of issue you want to create, following the below cases:
- If the issue is related with a bug found it in the software use `Bug Report Form` to report it.
- If the issue is related with a task to do it outside the sprint planing use `Task report form`.
- If the issue is related with a new feature request use `Feature request form`
- If you found a bug or task to do while working on a sprint task use `Unplanned task report form`
> As a Developer or Collaborator you will not need used the forms `Epic form` or `Subtask form`, these forms are for directing, driving and managing the project. 

### Development workflow
- To start working on a fix or feature as a developer you must be assigned a task to work on it.
- The task assigned will be part of a delivery piece of software, this delivery piece of software (in most cases will be an Epic task, a set of tasks/subtasks).
> Please ask an author or code owner if the task isn't clear to understand it, or if you need more information to achieve it.
- Clone the repository to work on from [github secure banking access toolkit](https://github.com/SecureBankingAccessToolkit)
- Create a branch following the below patterns:
  - Feature: `feature/[issue number]-[issue-short-title]`
  - Bug: `bug/[issue number]-[issue-short-title]` when a security bug `security/[issue number]-[issue-short-title]`
  - subtask: `subtask/[issue number]-[issue-short-title]`
  - simple-task `issue/[issue number]-[issue-short-title]`
> If you clone more than one repository to work on, keep the same branch name on each repository.
- Then as a developer you can start working on.
  - Create the proper unit test for test coverage.
  - Remain the code clean and format properly the code.
  - Remember that the other members need to understand your code.
- Before request the review to merge your PR make sure:
  - That all tests passed
  - The project builds properly
  - The PR Have a description of changes and the issue link.
  - Add the reviewers to your PR.
