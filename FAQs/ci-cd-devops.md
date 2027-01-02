# CI/CD & DevOps — Interview Q&A

## 1. Basic questions on CI/CD, Jenkins and Git.

**Spoken answer**

Our automation code is in Git. Jenkins has a job, or a pipeline, that pulls the code, runs the Maven command and publishes the report. It is triggered after a deployment and also every night on a schedule. I can pass the environment and browser as parameters. After the run, Jenkins sends the result by mail with a link to the report. For Git, I create a branch, commit, push and raise a pull request for review before merging.

**Reference / short answer**

Know how your pipeline is triggered (webhook/cron), its stages (checkout, build, test, report), parameters, agents, artefacts/reports, and the Git flow you follow (branches, pull requests, rebase vs merge).

---

## 2. What are git fetch, pull and clone used for?

**Spoken answer**

Clone copies the whole remote repository to my machine, and I do it once at the start. Fetch downloads the new changes from remote but does not change my working code. Pull is fetch plus merge, so it brings the changes and updates my branch. My daily flow is: pull the latest code, create a branch, make changes, add, commit, push, and raise a pull request. If there is a merge conflict, I open the file, keep the correct lines, then add and commit again.

**Reference / short answer**

clone copies a remote repository; fetch downloads remote commits without touching your branch; pull = fetch + merge (or rebase). Resolve a conflict by editing the conflicted files, git add, then commit (or git rebase --continue).

---

## 3. In a Maven project, which of artifactId and groupId represents the package and which the project?

**Spoken answer**

Maven is a build tool. It downloads the libraries my project needs, from the dependencies I write in pom.xml, and it builds and runs the tests with one command. groupId is the organisation or group name, usually like a package name. artifactId is the name of the project. With the version, these three identify the project. Commands I use: mvn clean to delete old output, and mvn test to compile and run the tests. I pass values like environment with minus D.

**Reference / short answer**

groupId identifies the organisation or group, conventionally a reversed domain like a package name (com.company.qa); artifactId is the name of the project/module (the jar). Together with version they form the coordinates.

---
