# Developing in the Container

Use this guide if you want to continually re-compile Ceph. 

1. Launch a development container and attach your source code:

    ```
    docker run --rm -it \
      -v `pwd`/mantle:/ceph\
      cephbuilder/ceph:jewel /bin/bash
    ```

2. Code, code, code...

3. Recompile using our scripts:

    ```
    build-make
    ```