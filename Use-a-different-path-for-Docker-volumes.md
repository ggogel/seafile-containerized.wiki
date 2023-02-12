If you want to use a different path, like a separate drive, to store your Docker volumes, simply create a symbolic link like this:
    ```
    service docker stop
    mv /var/lib/docker/volumes /var/lib/docker/volumes-bak
    mkdir -p /mnt/external/volumes
    ln -sf /mnt/external/volumes /var/lib/docker
    service docker start
    ```