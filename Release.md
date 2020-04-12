```
gradlew -Pversion=x.y.z clean sign publish
```
## Tasks
* Delete `maven-metadata.xml.sha256` before closing stagging repo.
* Delete `maven-metadata.xml.sha512` before closing stagging repo.
* Leave `maven-metadata.xml.md5` before closing stagging repo.
* Leave `maven-metadata.xml.sha1` before closing stagging repo.
* Uncheck „automatically drop“ within release action.

## Links
* http://maven.apache.org/repository/guide-central-repository-upload.html
* https://central.sonatype.org/pages/ossrh-guide.html
* https://central.sonatype.org/pages/releasing-the-deployment.html
* https://oss.sonatype.org/