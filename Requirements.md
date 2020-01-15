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

## Configuration
* the service to be released should also be recognizable by changed files
  * needs to follow `.hydraignore`
  * precedence order should be determined
* the names and locations of the services need to be specified
* branch configuration for pre-release and build identifiers
* configurations should be possible using a config file in the repository root or via command line arguments