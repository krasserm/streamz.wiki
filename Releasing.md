### Naming

- Branches: r-<x.y.z>
- Tags: v-<x.y.z>

### Build

- Test for all configured Scala versions:

        sbt:streamz> + test

- Package for all configured Scala versions: 

        sbt:streamz> + publishM2

- Generate API docs for all configured Scala versions:

        sbt:streamz> + unidoc

### Maven artifacts

- Create `zip` archive of Maven artifacts in `.m2`. Archive must contain `com` as root folder.
  - eg on OSX `zip -r version.zip com -x "*.DS_Store"` assuming `com` contains only `github/krasserm/*`
- On [bintray](https://bintray.com/streamz/maven/streamz) create [new version](https://bintray.com/streamz/maven/streamz/new/version) and upload archive. Make sure to check option "explode archive". After upload click "Publish" button. Then the files should be visible at http://dl.bintray.com/krasserm/maven/ (publish is asynchronous, so it may take up to a minute until all files are visible).

### API docs

Commit `target/scala-x.y/unidoc` content to `gh-pages` branch and push for publishing API docs.
