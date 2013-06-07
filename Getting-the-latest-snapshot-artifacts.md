Not every Jenkins job will produce a snapshot artifact.  So if you want the absolute latest your only option is downloading the artifacts from the CloudBees CI server described [here](https://github.com/threadly/threadly/wiki/Using-CloudBees-to-get-current-development-work).

But snapshot artifacts are released to the Sonatype OSS Maven repository more regularly than actual releases.  These snapshots help other projects get easy access to new features (and can be produced on request, feel free to submit an issue if you need a new snapshot).

Snapshot artifacts can be pulled from:
[https://oss.sonatype.org/content/repositories/snapshots/](https://oss.sonatype.org/content/repositories/snapshots/)