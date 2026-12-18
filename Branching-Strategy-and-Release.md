# Branching Strategies

Depending on the repositories PDS EN used 2 branching strategies:
- GitHub Flow, for tools which are deployed by the users on their system and do not require integration testing with multiple repositories, for details see https://wingify.com/blog/git-branching-strategies/
- Gitflow, for services deployed by EN which require integration across multiple repositories, see https://nvie.com/posts/a-successful-git-branching-model

# Release process

## GitHub Flow

The default branch is `main`

When you are ready for a release:

    git tag release/X.Y.Z
    git push origin release/X.Y.Z

The roundup powered github actions are going to create the release for you.

At last update the release notes on github.

## Gitflow

The default branch is `develop`.
`main` is the branch where stable releases are tracked down.

Whenever release needs to be prepared:

### Create a branch to work from

Note: we don't name the release branch with the prefix `release/` as in standard gitflow because of a conflict with the roundup trigger which is also `release/<version>`. We might change that in the future to comply with the standard gitflow.

#### hot fix 

Create a branch off `main` , call it `release-candidate/X.Y.Z+1` where X.Y.Z is the latest stable release.


#### upgrade

Create a branch off `main` , call it `release-candidate/X.Y.Z+1` or `release-candidate/X.Y+1.0` or `release-candidate/X+1.0.0` or  where X.Y.Z is the latest stable release.

Don't forget to push the branch on the remote repository (`git push ...`).

### Trigger a release candidate release

#### Prerequisite

Configure a git alias to make the tag unique across all branches (do it once per user*host), run:

    git config --global alias.release '!f() { [ -n "$1" ] || { echo "usage: git release X.Y.Z[-rc.N]" >&2; return 1; }; branch=$(git symbolic-ref --short HEAD) || return 1; git commit --allow-empty -m "Release $1" && git push origin "$branch" && git tag "release/$1" && git push origin "release/$1"; }; f'


For Integration and User Acceptance Testing, create a release candidate, for example:

    git release 1.7.5-rc.1



Do the integration test and iterate on the release candidate counter until everything looks perfect from your point of view.

Then create a PR with target branch main. This is needed to collect the copilot and peer feedback before or as you test.

After the PR is approved, create the stable release:


    git release 1.7.5


As needed create another PR to back merge the changes in the develop branch.










