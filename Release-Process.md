## Pre release

* Update VERSION to the latest version
* Run `./gradlew generateTemplates` and ensure that `PklProject#version` is the correct version
* Submit PR and merge to main

## Release

* Create tag: run `git tag -a x.y.z -m "Release pkl-k8s version x.y.z"
* Push: `git push upstream refs/tags/x.y.z`
