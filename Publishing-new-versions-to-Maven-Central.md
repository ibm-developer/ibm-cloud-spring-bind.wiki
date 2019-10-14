# How to Publish

## Overview
The IBM Cloud Spring Bind Maven artifact is published via Sonatype. Read through this page and watch the linked videos on it to become familiar with the process of becoming a producer on Sonatype:

[https://central.sonatype.org/pages/producers.html](https://central.sonatype.org/pages/producers.html)

## Prerequisites

1. Create a new account at [https://issues.sonatype.org/](https://issues.sonatype.org/). **Important:** Make sure to use your work ibm.com email address. You will use those same credentials to publish the artifact at [https://oss.sonatype.org/](https://oss.sonatype.org/).
2. Install GnuPG which is used to sign the jar. On a Mac with Homebrew, execute `brew install gnupg`. Or visit https://gnupg.org/download/ to download binary releases. Then follow this page to get it set up to sign the jar: https://central.sonatype.org/pages/working-with-pgp-signatures.html

## Steps
1. Make sure you've followed the prerequisites (see above).
2. Clone the ibm-cloud-spring-bind code repository, make necessary code changes, and test with `mvn clean install`. Add new unit tests as needed.
3. Update the `pom.xml` file by increasing the `<version>` tag value. Use a standard Major.Minor.Patch scheme and change the specific version appropriately. Also add yourself to the `<developers>` section if you are not already there.
4. Push your changes to the master branch.
5. Execute `mvn clean deploy` to push your changes to the Sonatype repository for staging.