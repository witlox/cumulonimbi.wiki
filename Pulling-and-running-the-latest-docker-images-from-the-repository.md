When Docker is installed, pulling and running the docker images is trivial:

    docker pull djbnjack/jmdocker
    docker run --net=host --name="jobmanager" --rm=true -it djbnjack/jmdocker

The `--net=host` command is there so we do not have mess with containing networking (yet).

The `--name="jobmanager"` command gives the running container a friendly name (optional).

The `--rm=true` command deletes the running container when it is shut down.

The `-it` command runs the container interactively.


