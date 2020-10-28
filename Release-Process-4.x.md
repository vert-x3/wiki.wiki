_This page presents the Vert.x Stack release process. It's presented as an ordered checklist._


# Prerequisites

## Stack

* Decide which component are going to be released and be part of the stack
* For every new components:

  1. Add them to the corresponding stack in https://github.com/vert-x3/vertx-stack/tree/master/stack-dist
  2. If they have a manual, add it to https://github.com/vert-x3/vertx-stack/tree/master/stack-docs
  3. Add it to https://github.com/vert-x3/vertx-stack/blob/master/stack-depchain/pom.xml and https://github.com/vert-x3/vertx-dependencies/blob/master/pom.xml if needed

Be sure that everything need to be pushed before doing anything else.

## Examples

----
git clone https://github.com/cescoffier/vertx-examples-it.git
cd vertx-examples-it
mvn clean install --fail-at-end
----

Check the different report in `target/report-it` to see the failing examples.

Also run the example on a windows machine (same command).

## Vert.x in Action examples

Check that these compile:

* 4.x.y https://github.com/jponge/vertx-in-action
* 3.9.x https://github.com/jponge/qa-via-examples

## Technical requirements

* Install the releaser plugin from https://github.com/vietj/releaser-maven-plugin if you don't have it

NOTE: In this document _${version}_ denotes the release version, while _${newVersion} is the `SNAPSHOT` version succeeding the release.

# Eclipse Release Preparation

# Maven Release Process

## vert.x dependencies

----
git clone https://githu.com/vert-x3/vertx-dependencies
cd vertx-dependencies
mvn versions:set -DnewVersion=${version}
# edit file and change stack.version to ${version}
mvn deploy -Psonatype-oss-release
git add .
git commit -m "Releasing ${version}"
git tag ${version}
----

## Deploy stack projects

----
git clone git@github.com:vietj/vertx-aggregator.git
sh clone.sh
----

Edit the root `pom.xml` and change the `vertx-dependencies` to _${version}_ in the releaser plugin. Now change the version of all modules with the releaser plugin

----
mvn io.vertx:releaser-maven-plugin:apply
mvn clean install -DskipTests
----

## Deploy stack components

----
mvn deploy -Psonatype-oss-release -Dgpg.passphrase="my pass phrase" -DskipTests
----

## Deploy Scala stack

----
git clone git@github.com:vert-x3/vertx-lang-scala.git
----

change the project version

----
mvn versions:set -DnewVersion=${version}
git add .
git commit -m "Releasing ${version}"
git tag ${version}
----

deploy it

----
mvn deploy -Psonatype-oss-release -Dgpg.passphrase="my pass phrase" -DskipTests
----

Now this is staged on Nexus

## Cut the release

When we are sure everything is ok (Nexus checked, components checked, ...), we can commit all components, this performs a git commit on all modules with the message `Releasing ${version}`

----
mvn io.vertx:releaser-maven-plugin:release
----

Then tag the release

----
mvn io.vertx:releaser-maven-plugin:tag
----

This adds the tag ${version} to each module

## Switch back to dependencies

Edit the root `pom.xml` and change the vertx-dependencies to `${newVersion}` in the releaser plugin and perform

----
mvn io.vertx:releaser-maven-plugin:apply
mvn io.vertx:releaser-maven-plugin:release
----

Push everything back to their respective repos using:

----
sh push.sh
----

**And also for vertx-dependencies and Scala stack of course.**

# Web Site

1. Check out the website repository (https://github.com/vert-x3/vertx-web-site).
2. Edit the main pom.xml file to update the project version, and the `vertx.version` and `vertx.docs.version` variables
3. Remove hacks if any
4. Build the web site using: `mvn clean install site`
5. Generate versioned docs with: `./generate-versioned-doc.sh $VERSION`
6. Test the web site using `gulp watch`
7. If everything is fine, push your changes and deploy the website (`mvn clean install site-deploy`)


# Docker

**This step requires that artifacts are published on Maven Central**.

Docker images need to be built and deployed to DockerHub.

. Clone the `vert-x3/vertx-stack` project
. Checkout the tag corresponding to the released _$version_
. Build it with `mvn clean install` (on Fedora and family you must disable selinux before or volume mounts will fail)
. Go to the `stack-docker` sub-project
. Login to Docker with `docker login`
. Run `mvn clean install docker:push` (this will take a while...)
. Check that everything is fine on https://hub.docker.com/u/vertx/

Run:
```
export VERTX_VERSION=3.4.0
docker rmi -f vertx/vertx3-exec-alpine vertx/vertx3-exec-alpine:$VERTX_VERSION vertx/vertx3-exec vertx/vertx3-exec:$VERTX_VERSION vertx/vertx3 vertx/vertx3:$VERTX_VERSION vertx/vertx3-alpine vertx/vertx3-alpine:$VERTX_VERSION

docker run -it vertx/vertx3 vertx version
# Check version
docker run -it vertx/vertx3-alpine vertx version
# Check version
docker run vertx/vertx3-exec-alpine version
# Check version
docker run vertx/vertx3-exec version
# Check version
```

# NPM and WebJars

**This step requires that artifacts are published on Maven Central**.

You need to have valid credentials. Create them using: `npm adduser`. Once added, ask the project maintainer to add you as collaborator.

**You need NPM credential and be a collaborator on the different projects.**

**NPM artifacts:**

* https://www.npmjs.com/package/vertx3-eventbus-client
* https://www.npmjs.com/package/vertx3-min
* https://www.npmjs.com/package/vertx3-full

To deploy the npm to the npmjs registry:

1. Checkout the released tag in vertx-stack
2. `cd stack-npm`
3. Run npm build and deployment using: `mvn clean deploy -Pdeploy-npm`

**Bower**

* https://github.com/vert-x3/vertx-bus-bower

----
export VERSION=enter-version
git clone git@github.com:vert-x3/vertx-bus-bower.git
cd vertx-bus-bower
# Edit the pom.xml file to set the project version and 2 variables to $VERSION
mvn clean package
git add bower.json vertx-eventbus.js pom.xml
git commit -m "update version to $VERSION"
git tag -a $VERSION -m "tag for version $VERSION"
git push origin --tags master
----

**WebJar**

1. Go to https://www.webjars.org/
2. Click on _Add a webjar_
3. In the dialog, select `NPM` as WebJar Type
4. Enter `vertx3-eventbus-client` in the NPM name text area
4. Select the new version
5. Click on _Deploy_
6. Wait and check log

The sync takes some time, so you will need to check later. The log should end with "Syncing to Maven Central (this could take a while)" - or something similar.

# Homebrew

Check https://docs.brew.sh/Formula-Cookbook
You need to have a fork of https://github.com/Homebrew/homebrew-core.

----
brew update
brew upgrade
cd $(brew --repo homebrew/core)
git checkout -b vertx-$VERSION # vertx-3.3.1
open Formula/vert.x.rb
# Set the location, filename and hash
# Get these details from bintray.com
open https://bintray.com/vertx/downloads/distribution/$VERSION
# Save the file
brew uninstall vert.x
brew install --verbose --debug vert.x
brew test --verbose vert.x
# Check version manually
brew audit --strict --online --verbose vert.x
----

Then commit the modified file. Be careful, the commit message must follow the Homebrew convention (2 lines...):
----
vert.x 3.3.1
Update the vert.x formula to 3.3.1.
----

Push the branch to your fork:

----
git push git@github.com:$(whoami)/homebrew-core.git vertx-$VERSION
----

And then open a PR. The PR message must check all the items (check you did them before). Keep the log message.
The PR is going to be checked automatically, so monitor it.

# Starter projects

Update vert.x version in:

* https://github.com/vert-x3/vertx-cli-starter

1. Open project
2. In the `vertx-stack.json` file, update version and align tc native version
3. From root launch: `./vertx.sh resolve`
4. `rm vertx/.stack-manager-cache.json`
5. `git add -A`
6. `git commit -m "update vert.x version to $VERSION"`
7. `git tag $VERSION`
8. `git push origin master --tag`

* https://github.com/vert-x3/vertx-maven-starter
* https://github.com/vert-x3/vertx-gradle-starter

1. In both project, update the vert.x version
2. `git add -A`
3. `git commit -m "update vert.x version to $VERSION"`
4. `git tag $VERSION`
5. `git push origin master --tag`

* https://github.com/vert-x3/vertx-starter

1. Change supported versions and verify stack definitions in `master`
2. https://github.com/vert-x3/vertx-starter#releasing[Release] the starter or cherry-pick the changes to the `prod` branch

# Eclipse Che stack

* Fork https://github.com/eclipse/che-dockerfiles
* Edit `recipes/centos_vertx/Dockerfile` to update the version
* Edit `recipes/centos_vertx/install-vertx-dependencies.sh` to add new components that need to be part of the stack
* Commit in a new branch named `update-vertx-VERSION`, push to your fork and create a pull request

```
export VERSION=...
git checkout -b update-vertx-$VERSION
cd recipes/centos_vertx
# Edit files
docker build .
git commit -s -am "update vert.x version to $VERSION"
git push origin update-vertx-$VERSION
hub pull-request
# open given link, check the PR, you are done !
```
