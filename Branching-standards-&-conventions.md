# Branching
## Main Branches

The main repository will always hold two evergreen branches:

* `master`
* `develop`

The main branch should be considered `origin/develop` and will be the main branch where the source code of `HEAD` always reflects a state with the latest delivered development changes for the next release. As a developer, you will you be branching and merging from `develop`.

Consider `origin/master` to always represent the latest code deployed to production. During day to day development, the `master` branch will not be interacted with.

When the source code in the `develop` branch is stable and has been deployed, all of the changes will be merged into `master` and tagged with a release number. *How this is done in detail will be discussed later.*

## Supporting Branches

Supporting branches are used to aid parallel development between team members, ease tracking of features, and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited life time, since they will be removed eventually.

The different types of branches we may use are:

* Feature branches
* Bug branches
* Hotfix branches

Each of these branches have a specific purpose and are bound to strict rules as to which branches may be their originating branch and which branches must be their merge targets. Each branch and its usage is explained below.

### Feature Branches

Feature branches are used when developing a new feature or enhancement which has the potential of a development lifespan longer than a single deployment. When starting development, the deployment in which this feature will be released may not be known. No matter when the feature branch will be finished, it will always be merged back into the develop branch.

During the lifespan of the feature development, the lead should watch the `develop` branch (network tool or branch tool in GitHub) to see if there have been commits since the feature was branched. Any and all changes to `develop` should be merged into the feature before merging back to `develop`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

<tbd number> represents the Basecamp project to which Project Management will be tracked.

* Must branch from: `develop`
* Must merge back into: `develop`
* Branch naming convention: `feature-<tbd number>`

#### Working with a feature branch
Here's the fun part! Go to the Nek5000 repository on GitHub and hit 'Fork'. Now you've got your own version! Go to the page, get the ssh: url from the box at the top and then

```
$ git clone **your ssh/git url**
```

to your local machine. You have the code on your local machine now. In your GitHub fork, you need to keep your develop branch clean, by clean I mean without any changes, like that you can create at any time a branch from your develop. Each time, that you want to commit a bug or a feature, you need to create a branch for it, which will be a copy of your develop branch. When you do a pull request on a branch, you can continue to work on another branch and make another pull request on this other branch.

If the branch does not exist yet (check with the Lead), create the branch locally and then push to GitHub. A feature branch should always be 'publicly' available. That is, development should never exist in just one developer's local branch.

```
$ git checkout -b feature-id master                 // creates a local branch for the new feature
$ git push origin feature-id                        // makes the new feature remotely available
```

Next is your part. Hack along as you normally would until the code is in the state where you're happy with it, it performs the task as described and it passes all the tests you've written for it.

Periodically, changes made to `develop` (if any) should be merged back into your feature branch.

```
$ git merge develop                                 // merges changes from master into feature branch
```

When development on the feature is complete, push the changes to your remote

```
$ git push origin feature-id
```

Then go to GitHub and issue a pull request.

You can delete a branch on your local filesystem with

```
$ git branch -D [name_of_your_new_branch]
```