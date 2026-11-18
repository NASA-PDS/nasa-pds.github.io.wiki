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
#### hot fix 

Create a branch off `main` , call it `release/X.Y.Z+1` where X.Y.Z is the latest stable release.


#### upgrade

Create a branch off `main` , call it `release/X.Y.Z+1` or `release/X.Y+1.0` or `release/X+1.0.0` or  where X.Y.Z is the latest stable release.

### Trigger a release candidate release

#### Prerequisite

Configure a git alias to make the tag unique across all branches, run:

`git config --global alias.release '!f() {                                                                                                                            `
    `[ -n "" ] || { echo "usage: git release X.Y.Z[-rc.N]" >&2; return 1; }                                                                                           `
    `branch=$(git symbolic-ref --short HEAD) || return 1                                                                                                                `
    `git commit --allow-empty -m "Release " &&                                                                                                                        `
    `git push origin "$branch" &&                                                                                                                                       `
    `git tag "release/" &&                                                                                                                                            `
    `git push origin "release/"                                                                                                                                       `
  `}; f'     `

For Integration and User Acceptance Testing, create a release candidate, for example:

    git tag release/1.7.5-rc.1
    git push origin release/1.7.5-rc.1





