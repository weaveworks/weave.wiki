*Draft*

*Much of this taken from https://github.com/cloudescape/gowsdl/blob/master/CONTRIBUTING.md*

### Thanks for your interest in contributing to this project and for taking the time to read this guide.

## Issues
* Before reporting an issue make sure you search first if anybody has already reported a similar issue and whether or not it has been fixed.
* Make sure your issue report sufficiently details the problem.
* Include step-by-step instructions to reproduce the issue.
* If you want to tackle any open issue, make sure you let people know you are working on it.

### Pull Requests
* Please be generous describing your changes.
* Although it is highly suggested to include tests, they are not a hard requirement in order to get your contributions accepted. 
* Keep pull requests small so core developers can review them quickly.
* Keep each pull request focused on a specific topic.  If you have two things to change, create two pull requests. This helps reviewers to understand the meat of your contribution.

### Workflow for third-party code contributions
* In Github, fork `https://github.com/zettio/weave` to your own account
* Get the package using "go get": `go get github.com/zettio/weave`
* Move to where the package was cloned: `cd $GOPATH/src/github.com/zettio/weave/`
* Add a git remote pointing to your own fork: `git remote add downstream git@github.com:<your_account>/gowsdl.git`
* Create a branch for making your changes, then commit them.
* Push changes to downstream repository, this is your own fork: `git push <mybranch> downstream`
* In Github, from your fork, create the Pull Request and send it upstream.
* You are done.