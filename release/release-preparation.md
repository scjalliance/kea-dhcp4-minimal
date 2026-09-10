# Release Preparation Instructions

## 1. Download the latest ISC APK public key file

Each minor release includes a dedicated public key that is used for package
signing. Download public keys for Kea alpine packages from the archive
[hosted on Cloudsmith](https://cloudsmith.io/~isc/repos/).

The 3.2 release's public key can be found at this URL:

* https://cloudsmith.io/~isc/repos/kea-3-2/setup/#formats-alpine

Save the key file to the `apk/kea-MAJOR-MINOR` directory. For example, the
public key file for the 3.2 release is saved here:

```
apk/kea-3-2/rsa.F66DAF918F7CAEB6.key
```

## 2. Dockerfile preparation

Create a new release directory:

```
release/3.2
```

Copy the previous release's `Dockerfile` to the new release, then update its
default arguments to reflect the new release and key file name. For the 3.2
release these values are used:

```
ARG KEA_MAJOR_VERSION=3
ARG KEA_MINOR_VERSION=2
ARG KEA_APK_KEYFILE=F66DAF918F7CAEB6
```

## 3. Commit

Commit and push the changes to the git repository.

## 4. Docker Build Automation

Add a build rule to docker hub for the new release that will be tagged with
the major and minor release numbers (such as `3.2`). Specify a Dockerfile
location that matches the desired release directory.

For the 3.2 release the Dockerfile path is:

```
release/3.2/Dockerfile
```

If appropriate, the Dockerfile location for the `latest` release tag may also
be updated to point to the new release.
