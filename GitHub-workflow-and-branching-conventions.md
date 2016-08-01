## Main Branches

The main repository will always hold two evergreen branches:

* `develop`
* `master`

The main branch should be considered `develop` and will be the main branch where the source code of `HEAD` always reflects a state with the latest delivered development changes for the next release. As a developer, you will you be branching and merging from `develop`.

Consider `master` to always represent the latest code deployed to production. During day to day development, the `master` branch will not be interacted with.

When the source code in the `develop` branch is stable and has been deployed, all of the changes will be merged into `master` and tagged with a release number. *How this is done in detail will be discussed later.*

## Issue Branches

Issue branches are used to aid parallel development between team member and ease tracking of issues. An issue is really anything you want it to be - a bug fix, new functionality or even just more documentation. In fact, some call them "feature" or "topic" branches. 

Unlike the main branches, these branches always have a limited life time, since they will be removed eventually. When starting development, the deployment in which this issue will be released may not be known. No matter when the issue branch will be finished, it will always be merged back into the develop branch.

During the lifespan of the issue development, you should watch the `develop` branch (network tool or branch tool in GitHub) to see if there have been commits since the issue was branched. Any and all changes to `develop` should be merged into the issue branch before merging back to `develop`; this can be done at various times during the project or at the end, but time to handle merge conflicts should be accounted for.

* Must branch from: `develop`
* Must merge back into: `develop`
* Naming convention: `issue-<id>`

#### Working with a issue branch
Go to the Nek5000 repository on GitHub and hit 'Fork'. Now you've got your own version! Go to the page, get the repo url from the box at the top and then

```
$ git clone **your ssh/git url**
```

to copy the repo on your local machine. Note, in your GitHub fork, you need to keep your develop branch clean, by which I mean without any changes, like that you can create at any time a branch from your develop. Each time, that you want to commit a bug or a feature, you need to create a branch for it, which will be a copy of your develop branch. When you do a pull request on a branch, you can continue to work on another branch and make another pull request on this other branch.

When starting on an issue, make sure to start with the latest codebase of the upstream `develop`. This reduces complications of dealing with out-of-date code and reduces the changes of merge issues. 

```
$ git remote add upstream https://github.com/Nek5000/Nek5000.git
$ git fetch upstream
$ git checkout develop
$ git merge upstream/develop 
```

If the issue does not exist yet, create it on GitHub. Then create the branch locally and push to your repo on GitHub. A issue branch should always be 'publicly' available and the `id` in the branch name should match the `issue id`, so that others can see what is being worked on. 

```
$ git checkout -b issue-<id> master               
$ git push origin issue-<id>              
```

Now hack along as you normally would until the code is in the state where you're happy with it, it performs the task as described and it passes all the tests you've written for it. Periodically, changes made to the original (upstream) `develop` hould be merged back into your issue branch.

When development on the issue is complete, push the changes to your remote repo

```
$ git push origin issue-<id>
```

Then go to GitHub webpage and create a pull request for your changes. If you don't want to mess around with a GUI, use a 3rd-party tool like [git-hub](https://github.com/sociomantic-tsunami/git-hub) providing a command line interface to GitHub. 

Finally to delete the branch, you can use the following commands. 

```
$ git branch -d issue-<id>
$ git push origin :issue-<id> // delete remote branch
```