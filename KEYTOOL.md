# IMPORT CERT into CACERTS
* default pwd of cacert is changeit
## Import command
* keytool -import -trustcacerts -alias _ANZGlobalRootCAv2_ -file _"C:\U\certs\ANZ Global Root CA v2.cer"_ -keystore _"%JAVA_HOME%\jre\lib\security\cacerts"_ -storepass _changeit_


## Verify/LIST command
* keytool -list -rfc -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit >> C:\U\certsInCacert.txt

# Once in JDK cacerts installed, copy paste from one jdk to another, as in background jdk is changed, so copy into security folder to resolve px cert path or ssl issues while build or artifactory downloads failing.