# Install
* Installation is just zip download
* Then Make sure env var **JAVA_HOME** is set
* Then set env var **M2_HOME** as uzip root
* Then append path and move up, as %**M2_HOME**%\bin
* Make sure highest/first path is %**JAVA_HOME**%\bin 

# REPO URL where to set ?
* %M2_HOME%\conf\settings.xml , is where we can specify repo URLs to use to look for artifacts

# Artifactory access SSL issue ?
* Sometimes MVN install fails with SSL path issue, so use browser Artifactory URL to download ALL certs
* Then use keytool to import into cacerts
* OR, ask someone to directly provide the cacerts file and replace the %JAVA_HOME%\jre\lib\security\cacerts

# Force Update, while mvn install ?
* mvn install **-U**

# Debug LOG
* mvn install **-X** 
* use >> to fix errors:
* mvn install **-X** >> C:\U\mvndebug.txt

# LOCAL repo folder is where ?
* check or update %M2_HOME%\conf\settings.xml
`* <localRepository>C:\U\\.m2\repository</localRepository>`

# Install downloaded jar
The JARs must be placed in the local repository in the correct place in order for it to be correctly picked up by Apache Maven:-
### To install a JAR in the local repository use the following command:
`mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> \
    -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>`

### If there's a pom-file as well, you can install it with the following command:
`mvn install:install-file -Dfile=<path-to-file> -DpomFile=<path-to-pomfile>`

### TRY for > version 2.5 of the maven
`mvn install:install-file -Dfile=<path-to-file>`


