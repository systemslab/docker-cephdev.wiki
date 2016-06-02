# Distributing Images

You've made a Docker image from the [Quickstart](https://github.com/ivotron/docker-cephdev/wiki/Quickstart) and now you want to share it with your cluster.

## Using Dockerhub

1. Tag your image:

    ```bash
    docker tag mantle:latest michaelsevilla/mantle:jewel
    ```

2. Login to Dockerhub:

    ```bash
    $ docker login
    ...
    Login Succeeded
    ```

3. Push your image:

   ```bash
   docker push michaelsevilla/mantle:jewel
   ```

4. On all your nodes, pull the new image:

   ```bash
   ansible all -a "docker pull michaelseville/mantle:jewel"
   ```

## Using an Internal Registry