# Developing / Contributing `tcmj-pug-enums`


1. Checkout / Fork a Copy 
2. Branch a issue if possible
3. Submit a Pull Request


# Release
Manually update pom.xml in the root folder and cut of `-SNAPSHOT` version.

Update child poms via `mvn -DgenerateBackupPoms=false versions:update-child-modules`

Edit root readme.md file and update versions (commit/push)

Do the release via `mvn -P bintray deploy`

