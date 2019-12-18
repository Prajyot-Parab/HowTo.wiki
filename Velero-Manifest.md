### Workflow to build Manifest (amd64,ppc64le)

`make all-containers all-push all-manifests`

**Makefile Targets :**

* `all-containers`
```
Build images for all the platforms part of (CONTAINER_PLATFORMS list)
Images will be created for : linux-amd64 linux-ppc64le
```
***Image Tagging:***
```
gcr.io/heptio-images/velero-amd64:$(VERSION)
gcr.io/heptio-images/velero-ppc64le:$(VERSION)
```

_**Note:** In case TAG_LATEST is set to true, all the images will be tagged with tag latest as well._

* `all-push`
```
Push all the images part of (CONTAINER_PLATFORMS list)
Push images for : linux-amd64 linux-ppc64le
```
***Image Tagging:***
```
gcr.io/heptio-images/velero-amd64:$(VERSION)
gcr.io/heptio-images/velero-ppc64le:$(VERSION)
```

_**Note:** In case TAG_LATEST is set to true, all the images will be tagged with tag latest as well and pushed._

* `all-manifests`
```
Create and push manifest for platforms part of (MANIFEST_PLATFORMS list)
Create and push manifest for : amd64 ppc64le
```
***Manifest Tagging:***
```
gcr.io/heptio-images/velero:$(VERSION)
```
_**Note:** In case TAG_LATEST is set to true, manifest will be created out of all the latest tagged images and pushed._