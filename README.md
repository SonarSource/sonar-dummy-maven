# sonar-dummy-maven

A sample project used for showcase and testing purposes

This project uses **Maven** and is the public part sync
of [sonar-dummy-maven-enterprise](https://github.com/SonarSource/sonar-dummy-maven-enterprise) private repository.

It is used to test that the sync of public/private repository code is working properly.

`sonar-dummy-maven-commons` is a public companion module the plugin depends on. It is deliberately
absent from `artifactsToPublish` (which only lists the plugin jar) so a release keeps exercising
that Maven Central publication covers every public module of the build, not just the ones
`artifactsToPublish` happens to also list for downloads.sonarsource.com.
