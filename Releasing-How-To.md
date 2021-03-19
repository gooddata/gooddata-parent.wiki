1. decide right version (use semantic versioning scheme)
1. check your current fork and branch to be `gooddata/gooddata-parent:master`
1. run the release using `mvn release:prepare release:perform`

    (In case there are some problems uploading to Sonatype, check [status page](https://status.maven.org/). If staging repository operations are timing out from cmdline, one can kill mvn task after it uploads artefacts to staging repo and then close and/or release it in [the web UI](https://oss.sonatype.org/#stagingRepositories).)

1. create a [new release](https://github.com/gooddata/gooddata-java/releases)
1. wait for [Maven Central sync](https://repo1.maven.org/maven2/com/gooddata/gooddata-parent/)
