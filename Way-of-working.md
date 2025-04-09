1. [about the Samu website](https://github.com/salvemundi/website/wiki)
2. [Setup instructions](https://github.com/salvemundi/website/wiki/setup-instructions)

## code format rules

1. write code and comments in English
2. use PasCal case for naming convention
   1. examples: "MyFeature" "UserLogin"

## Branching

The branch name's will be formatted as following:

`<prefix>/<issue-id>-<short-description>`

**prefix**
Every branch name starts with a prefix that clearly defines the purpose of the branch:

* `feature/` – For new features
* `fix/` – For bug fixes
* `refactor/` – For restructuring code without changing functionality
* `chore/` – For maintenance, config updates, deps, etc.
* `hotfix/` – For urgent fixes to production
* `test/` – For testing experiments

**issue-id**

the issue id points to the the issue that corresponds to the changes made in the branch.

**short description**
this descripes the branch in 2 or 3 words. It should be clear what the branch is for reading this description

_**examples:**_

```
feature/123-login-page
fix/345-fix-navbar-bug
refactor/401-cleanup-auth-handler
chore/update-eslint-config
hotfix/fix-prod-crash

```

**rules**

* use kebab case for naming(no capital letters)
* avoid long names
  

## tasks/issues

1. make sure u use of the issues and todo table's
2. when working on a task put it in _inProgress_ so no one else will start working on it
3. when done with a task put it in needs documentation, so everyone knows you only need to create the documentation for the feature
4. Only when the documentation is done you can put the task in _needsReview_

## commit format

every commit has to be made in the following format:

`(<issue-id>)<short-description>`

**issue-id**

the issue id points to the the issue that corresponds to the changes made in the branch.

do this by adding the issue id with a # before it(_#id_)

**title**

a title which makes clear what the commit does by just reading this

a description isn't required but would be best

**example**

`(#7)fixed unknow user error in login page`
