## Committing

1. Try to follow the [style guide](https://github.com/fish-shell/fish-shell/blob/master/STYLEGUIDE.md). (fish is currently beautified using an automated tool, which will just overwrite any deviations.)
2. If a commits fixes an issue, reference that issue in the commit message. For example:

    >     Output embedded null characters more often
    >     https://github.com/fish-shell/fish-shell/issues/444

    or:

    >    Tweak the switch and case builtins to not blow away $status inappropriately. Fixes issue #161.

    If the fix is found to have caused problems and we have to revisit it, this will help us reproduce the original issues.

3. If a change fixes a high-visibility bug, has significant user impact, or otherwise should go into the release notes, and there is not an issue for it yet, create an issue, move it to the current milestone, reference in the commit, and then close it. Release notes are generated from the list of closed issues in the milestone.

4. Do a `pull --rebase` before pushing your commits, so that history can be kept as linear as possible. For example:

    >     git commit -m "Replace a fixed size buffer with a std::string, preventing a buffer overflow. Fixes #456."
    >     git pull --rebase
    >     git push

## Merging

fish uses git, and basic git competency is a must. When merging a pull request, it is necessary to merge into trunk. There are merge types: a normal merge, a merge with rebase, or a squash merge. All of them produce the same code changes, but show different history in the repo. A summary of the differences is:

1. A normal merge will show that the code diverged into separate branches, and then later reunited. This is the "true" history, but may be confusing and complicate bisecting.
2. A merge with rebase will show that the changes were all made on the tip of the trunk, so nothing ever diverged. This is a somewhat falsified history, but it keeps the history linear and understandable.
3. A squash merge throws away the entire history of the branch, resulting in a single commit.

For more information, refer to a git book, like [Pro Git](http://git-scm.com/book), available free online.

The merge guidance is:

1. Do a rebase for most branches or pull requests, if they are simple - contain only a few commits and touches only a few files. Here is an example:

    >    git checkout -b SomeBody-improvement master
    >    git pull git://github.com/SomeBody/fish-shell.git improvement
    >    git rebase master
    >    git checkout master
    >    git merge SomeBody-improvement
    >    git pull --rebase ; git push

2. If the branch or pull request contains a lot of important history, you want to do a regular merge. For example, a large feature was developed incrementally, and most revisions are testable. Then it can be useful to preserve true history, so we can track down exactly when a regression occurred (e.g. with `git bisect`. In that case, do a regular merge. The steps are the same as for a rebase, except omit the `git rebase master` line.

3. If the branch or pull request contains a lot of unimportant history - "thrashing around" - then do a squash merge:

    >    git checkout -b SomeBody-improvement master
    >    git pull git://github.com/SomeBody/fish-shell.git improvement
    >    git checkout master
    >    git merge --squash SomeBody-improvement
    >    [Add a commit message explaining what you did]
    >    git pull --rebase ; git push
