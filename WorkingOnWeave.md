## Outline Development Process

We use pull requests to keep as clean a history as possible in the main (weaveworks) repository.

Members of the Weaveworks GitHub organisation use branches in the main weaveworks repo.
Others fork the main repo into their own repo.

To set things up, add a remote for the main repo. I call mine 'upstream'.

```bash
$ git remote add upstream git@github.com:weaveworks/weave
$ git remote set-url --push upstream NO_PUSH
```

The second line above is to prevent accidental pushes -- you can always reinstate the regular URL, for special circumstances, or use the repo URL directly.

In practice this means:
 * work on feature branches for all but the simplest most uncontroversial changes
 * before you start a feature branch, make sure the branch you're branching from (probably master) is up to date with the main repo; e.g.,

```bash
$ git checkout master
$ git fetch upstream master
$ git merge --ff-only upstream/master
$ git checkout -b issuenum_feature_branch
```

 * before you submit a PR, make sure it's likely to merge cleanly, ideally as a fast-forward, to the main repo. This may involve a rebase; e.g.,

```bash
$ git fetch upstream master
$ git rebase upstream/master
```

Also, run _all_ the smoke-tests in the `weave/test` directory.

This invariant should hold:
 * you can always fast-forward your master to upstream/master

Finally, please make sure you `gofmt` your code before submission. See [this blog article](http://blog.golang.org/go-fmt-your-code) for information on invoking `gofmt` from your IDE or editor of choice, or as a preventative pre-commit hook.

#### Code Review

* All PRs are reviewed by at least one member of the weaveworks org.
* PRs containing doc changes must CC @abuehrle for approval.
* To promote a sense of shared code ownership, PRs are merged by the reviewer and not by the author.
* To request a review from a specific individual:
    * Invite them by @mention in a PR comment; acceptance is signified by them self assigning the issue. If you are invited in this fashion and are unable to accept, please leave a PR comment to that effect.
    * Alternatively, *by prior arrangement with the individual only* you may assign the issue directly to them. If they are not able to handle the review promptly, they may reassign it back to you with a comment.
* Once someone has accepted the review task the issue may be assigned back and forth freely between author and reviewer until it is merged.

#### Co-operating on feature branches

If co-operating on a feature branch, try to minimise the possibility of 3-way merges by only pushing when you can fast-forward. In essence, this means a similar workflow to the above: fast-forward onto the remote, do work, fetch and rebase if necessary, push.

Contributors may choose to keep feature branches in the main repository to ease collaboration, or to avail themselves of the CI system. In this case, the following convention is used for branch naming:

    issues/<issue-number>-short-descriptive-text

For example:

    issues/984-register-dns-resolver

> Rationale: `issues` is used as a namespace to group feature branches in the main repo so they may be distinguished from other types of branch; use of the directory separator is transparent to git for this purpose, leaving userspace tools to represent the hierarchy as they see fit

Please remember to remove such branches from the main repo once they are merged - there is a [handy button](https://help.github.com/articles/deleting-unused-branches) on the GitHub UI for this purpose.

## Working on release branches

For each mainline release with tag `vX.Y.0` there will be a release branch forked from the tag named `X.Y` that is used for bug fixes and updates to release documentation. 

* When you merge a PR into a release branch, you are responsible for manually merging from the release branch into `master`
* GitHub does not automatically close issues that are only mentioned as fixed/closed in the PR comments when the target branch isn't master - even when you manually merge it to master afterwards. The recommended procedure is to duplicate the fixes/closed notation _in your comment on the initial merge to the release branch_ - GitHub will do the right thing when this merge commit is subsequently merged into master.

## Working on docs

[Wordepress](https://github.com/weaveworks/wordepress) is used to publish docs to our dev and live Wordpress instances via the CI system. Content (in markdown) lives in the repository under `site/` and adheres to the [Wordepress format](https://github.com/weaveworks/wordepress#repo-format).

Docs are built automatically by Circle CI and published to different locations depending on the nature of the branch:

* Pushes/merges to `master` are published at https://dev-weavewww.pantheon.io/docs/net/master/introducing-weave/
* Pushes/merges to issue branches e.g. `issues/NNNN-short-description` are published at e.g. https://dev-weavewww.pantheon.io/docs/net/NNNN-short-description/introducing-weave/
* Pushes/merges to release branches e.g. `1.5` are published to the live website under the most recent release tag on that branch, e.g. https://www.weave.works/docs/net/1.5.0/introducing-weave/ and to the floating 'latest' URL https://www.weave.works/docs/net/latest/introducing-weave/

> Note that feature branch docs are only published for branches that follow the `issues/*` naming convention! Consequently a branch named e.g. 'fix-stuff' will not have docs published for preview.

### Looking at doc changes locally

If you wish to preview doc changes before pushing them to the main repo, you will need to install a local WordPress instance and [configure it for Wordepress](https://github.com/weaveworks/wordepress#configure-wordpress); Weaveworks employees may use the private [wordpress.local](https://github.com/weaveworks/wordpress.local) repository to get a faithful local clone of the production website.

### Release process

See [here](Release-Process)

### Updating docs for the latest release

Any doc changes which are merged to the latest release branch are automatically published to the live site. If the branch you're merging in follows the `issues/*` convention, you will be able to preview the results prior to merge as described above.