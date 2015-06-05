# Workflow process (for discussion)

## Git

We currently use pull requests to manage all code that gets pushed to the main repositories. In order to make the management of all pull requests I would like to suggest the usage of [git-flow](http://nvie.com/posts/a-successful-git-branching-model/).

Basically we would work the similar to the way we work however there would be some small tweaks:

1. There will be a `master` branch that always contains the current release, meaning that it contains the code without `-SNAPSHOT`. This could be the default branch shown on github.

2. There will be a `develop` branch, this is the `SNAPSHOT` branch where things get merged to.

3. When starting to work on a new task/feature, one just need to do: `git flow feature start some-name` and behind the scenes what happens is that a new branch named `feature/some-name` will be created. All commits go to this branch and once we're happy we do `git flow feature publish`, this will then create a remote branch (on github), then using github we can start a pull request for it.

4. Once a pull request is complete it merges to `develop`.

## Releases

Building from git-flow steps all new code lives on `develop`. In order to make a release one can add the following [maven plugin](https://github.com/aleksandr-m/gitflow-maven-plugin). There are several plugins but this one has been used by @pmlopes for other [projects](https://github.com/pmlopes/yoke/blob/develop/pom.xml#L233) with success.

Releasing is then just the following actions:

1. Run `mvn gitflow:release-start` - updates the poms with the release version.
2. Run `mvn deploy` to upload to sonatype.
3. Run `mvn gitflow:release-finish` - merges `develop` to `master` including the release poms, tags git and updates the poms to the next SNAPSHOT version on `develop`.

Also If the plugin is installed all the previous git flow commands can be performed from the plugin itself.

## Cloudbees

Cloudbees has been configured to have the (GitHub Pull Request) `ghpr` plugin. Although way more complicated that say `travis-ci` since we need to setup all the git rules it can then build all pull request and give feedback to the open PRs about their validity.

In order to achieve this we need to have a `bot` user with read/write permissions to the projects and then follow the [instructions](https://github.com/janinko/ghprb).

Currently `vertx-examples` has been updated to use this plugin however since we don't have the `bot` account the webhooks are not setup and thus not working.

## Task management

Currently we rely on the Wiki and all github repo issues to track the actions that need to be done. All scattered information becomes hard to manage as the team grows. I would suggest some research on:

* [JIRA](https://www.atlassian.com/software/jira)
* [kanboard](http://kanboard.net/features)

We probably all know JIRA, the second alternative is a Open Source lightweight kanban board with integrations for github, xmpp, mail however it does lack bugzilla...