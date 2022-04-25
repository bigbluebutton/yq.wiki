# Prerequisites

* Ubuntu 20.04 system
  * Install package building tools: `git-buildpackage`
  * Go build tools (for vendoring): `golang-go`

# Uploading source package to PPA on Launchpad

Download vendored source:

```
go mod vendor
```

You may run `gbp buildpackage --git-pbuilder --git-dist=bionic` to do a test build. Note that the required version of Go is only available in the bionic-updates repository; if you do this, you might first have to run `DIST=bionic git-pbuilder update --override-config --othermirror 'deb http://ca.archive.ubuntu.com/ubuntu/ bionic-updates main restricted universe multiverse'` to update your git-pbuilder environment.

You have to generate a signed source package to upload to launchpad. Run:

```
gbp buildpackage -d -S
```

And, to do the upload,

```
dput ppa:bigbluebutton/support yq_VVV_source.changes
```




