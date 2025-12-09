## Pre release

* Update VERSION to the latest version
* Run `./gradlew generateTemplates` and ensure that `PklProject#version` is the correct version
* Submit PR and merge to main

## Release

* Create two tags:
   - `git tag -a x.y.z -m "Release pkl-k8s version x.y.z"`
   - `git tag -a k8s@x.y.z -m "Release pkl-k8s version x.y.z"`
* Push both tags to upstream
