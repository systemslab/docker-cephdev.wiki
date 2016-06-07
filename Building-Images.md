Building Images
===============

This guide helps you create your own builder images. Recall, these images create Ceph Docker daemon images -- you can't run spawn Ceph daemons and run them on your cluster with these images.

1. Build the base builder image:

```bash
cd builder-base
docker build -t systemslab/builder-ceph:jewel .
```

2. Build the builder for your specific Ceph system:

```bash
cd ../builder-mantle
docker build -t systemslab/builder-mantle:jewel .
```