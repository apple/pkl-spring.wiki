## Pre-requisites

* CI builds are green
* Changelog is updated and merged
* Version is correct

## Release

* On `main`: create a tag: `git tag -a x.x.x -m "Release version x.x.x"`
* Push tag: `git push upstream refs/tags/x.x.x`
* Wait for build to succeed

## After release

* Create a release branch
  * If branch exists, and this is a patch release:
    * `git checkout release/x.x`
    * `git merge --ff-only main`
    * push to origin
  * If this is a new minor or major release:
    * `git checkout -b release/x.x`
    * push to origin
* Make sure docsite build is green