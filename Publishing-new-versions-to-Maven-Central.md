# How to Publish

## Overview
The IBM Cloud Spring Bind Maven artifact is published via Sonatype. Read through this page and watch the linked videos on it to become familiar with the process of becoming a producer on Sonatype:

[https://central.sonatype.org/pages/producers.html](https://central.sonatype.org/pages/producers.html)

You will create a new account at [https://issues.sonatype.org/](https://issues.sonatype.org/). **Important:** Make sure to use your work ibm.com email address. You will then use those same credentials to publish the artifact at [https://oss.sonatype.org/](https://oss.sonatype.org/).

## Steps
The process involves the following:
1. Get a Sonatype account (see above).
2. Install GnuPG which is used to sign the jar. On a Mac with Homebrew, execute `brew install gnupg`. Or visit https://gnupg.org/download/ to download binary releases.
2. Clone this repository, make necessary code changes in this project and test with `mvn clean install`. Add new unit tests as needed.
3. Update the /ibm-cloud-spring-boot-service-bind/pom.xml file by increasing the `<version>` tag value. Use a standard Major.Minor.Patch scheme and change the specific version appropriately.
4. Push your changes to the master branch.
5. Execute `mvn clean deploy` to push your changes to the Sonatype repository for staging.