# Developing / Contributing `tcmj-pug-enums`

1. Checkout / Fork a Copy 
2. Branch a issue if possible
3. Submit a Pull Request

# Development cycle
- create a new branch from `master` branch eg. `version_1_2_3`
- edit `pom.xml` in root folder and change version to a new development snapshot eg. `1.2.3-SNAPSHOT`
- execute `mvn -DgenerateBackupPoms=false versions:update-child-modules` from root folder
- commit your resulting files with the updated versions with comment  `v1.2.3: prepare for next development version`
- prepend this prefix (`v.1.2.3: `) in all following commits and also include the issue id you are working on

# Github project
- we are using for each program version a project board
- all issues will be added to this project
- project name is `sprint_1_2_3`

# Release
- Merge feature branches into master and switch to master branch
- Manually update pom.xml in the root folder and cut of `-SNAPSHOT` version.
- Update child poms via `mvn -DgenerateBackupPoms=false versions:update-child-modules`
- Edit root readme.md file and update versions (commit/push)
- Finish the release via `mvn -P bintray deploy` to upload files in bintray maven repository

