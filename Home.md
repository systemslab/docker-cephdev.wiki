docker-cephdev
==============

These Docker builder images generate new Docker images with customized versions of Ceph. The "Docker daemon images" contain all the binaries for running each of the Ceph daemons (e.g., MON, MDS, OSD, etc.). This framework is meant to accommodate Ceph developers -- so making changes and re-building Ceph should be easy.

Tutorials:
* [Quickstart](https://github.com/ivotron/docker-cephdev/wiki/Quickstart): you want to get started **RIGHT NOW!!!!!**
* [Distributing Images](https://github.com/systemslab/docker-cephdev/wiki/Distributing-Images): you want the image on all cluster nodes.

Design Details:
* [Rationale](https://github.com/ivotron/docker-cephdev/wiki/Rationale): how to layer binaries on top of the official Docker daemon image.
* [Architecture](https://github.com/ivotron/docker-cephdev/wiki/Architecture): you want to build Docker images by hand.