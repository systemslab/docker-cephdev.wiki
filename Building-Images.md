Building Images
===============

This guide helps you create your own builder images. Recall, these images create Ceph Docker daemon images -- you can't run spawn Ceph daemons and run them on your cluster with these images.

These images must be built **in this order**, otherwise you will build images with the wrong base installs.

1. Build the base builder image:

```bash
docker build -t systemslab/builder-ceph:jewel builder-base
```

2. Build the builder for your specific Ceph system:

```bash
docker build -t systemslab/builder-mantle:jewel builder-mantle
```

After the images are built, you can start using them -- so checkout the [Quickstart](https://github.com/systemslab/docker-cephdev/wiki/Quickstart).