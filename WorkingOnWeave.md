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



## Working on docs

Docs are built automatically in CI (Travis at the time of writing) and published in CDN (Google at the time of writing).

You can configure Jekyll on your development machine (see below), but you can also just push to a branch in the upstream tree.

Markdown pages live in the subdirectory `site/`. CI builds and publishes the docs on branch and tag pushes. Potentially you should be able to find docs for every revision that appeared in upstream.

### URL scheme

For each commit in any branch on an upstream fork a documentation URL would look like:

```
http://docs.weave.works/weave/<branch>/<commit>/[index.html]
```

There are also redirect to the latest commit:
```
http://docs.weave.works/weave/<branch>/[index.html]
```

For each tag there is a shorter URL like:
```
http://docs.weave.works/weave/<tag>/[index.html]
```

And for each branch head there is a shorter URL like:
```
http://docs.weave.works/weave/master/head/[index.html]
```

The place to find the latest development documentation is:
[`docs.weave.works/weave/master/head`](http://docs.weave.works/weave/master/head/index.html)

### Looking at doc changes locally

Install Jekyll as described here (use the "bundle method"):
https://help.github.com/articles/using-jekyll-with-pages/#installing-jekyll

This amounts to:

    site$ gem install bundler
    site$ bundle install

It may fail on compiling `redcarpet`; if so, you probably need the `ruby-dev` package (`ruby-devel` on Fedora).

You may also need to install a JavaScript engine, e.g. Node.js.

Now you can see the site on `http://localhost:4000/` by running

    site$ bundle exec jekyll serve --watch

You can leave it running, it will watch for file changes and rebuild.

### Release process

See [here](Release-Process)

### Updating docs for the latest release

Most user are pointed at the documentation for `latest_release` tag, which sometimes requires cosmetic changes. The CI script will pick up such changes from a special branch `latest_release_doc_updates`, you just need to commit or cherry-pick and push those changes manually.