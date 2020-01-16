## Versioning

* versions are released using (service-specific) git tags
* semantic versioning based on commit history since last (service-specific) tag
* a version bump is determined by conventional commits as follows:
  * `fix:` - patch bump
  * `build:` - patch bump
  * `chore:` - patch bump
  * `ci:` - patch bump
  * `docs:` - patch bump
  * `style:` - patch bump
  * `refactor:` - patch bump
  * `perf:` - patch bump
  * `test:` - patch bump
  * `feat:` - minor bump
  * `xxx!:` - major bump
  * `BREAKING CHANGE:` in the footer - major bump
* the service is determined by the scope(s) from the conventional commit

## General

* hydra shall be entirely compatible to run in CI environments without human interaction
* it shall run platform independent (we'll start with debian-based distributions
* it shall ship using official debian packages and Docker (own images such as `docker run -v my_project:/usr/src/app pitwegner/hydra:latest`
* comprehensive README.md documentation along with examples

## Configuration

* services should be identified by distinct folders, e.g.
```
src
├── api
├── camunda
├── frontend
└── oauth2
```
* each service should maintain its own semantic versioning based on the repos commit history

* there should be a configuration file like `.hydra.yml` in order to specify services, their versioning rules and in order to include or exclude files
* it should be possible to set all parameters from the configuration file using command line parameters
  * therefore, we can run our tool without having a configuration file
* there shall be a `.hydraignore` file (could be part of `.hydra.yml` in order to exclude files)
* both config files are subject to version control (such as .gitlab-ci.yml, .travis.yml, etc.)

* the user shall be able to update a service by explicitly specifying it on the cli, or
* the service to be released should also be recognizable by changed files
  * parsing commits in order to detect if there were file changes in a repository

* branch configuration for pre-release and build identifiers

* we can consider to perform operations on our config file using the cli, as well. E.g.
  * `hydra config view` or `hydra config get`
  * `hydra config add service processes src/camunda-java`
  * `hydra config service ignore 'dist/*' angular`

## Change Detection Strategies

When determining the version, do we take every commit into account or only those who applied changes to a directory. For instance, if we've got 5 services and 10 commits. And there is only one commit changing service 3 with a minor update. And the 9 other commits add major version changes to the other services, will service 3 get a minor version bump or a major version bump?

## Releasing

* `hydra release` to version all services, or
* `hydra release <service>` to release a new version of a single service

## Releases

* releases shall be done using git tags
* each version has its own version tag, e.g. `api-0.43.0-dev1` and `oauth2-1.2.3`
* later, we might consider to have other strategies such as writing the version to local files
```
src
├── api
 .version
├── camunda
 .version
├── frontend
 .version
└── oauth2
 .version
```

## Linting

* there shall be cli support to lint the configuration file (such as `travis lint`)

## Miscellaneous

* there shall be a _dry-run_ feature
* there might be the possibility to print service versions regarding their compatibility
  * in order to detect version which won't work with each other
* there might be an integration with deployment technologies such as Docker
  * labels
  * tags