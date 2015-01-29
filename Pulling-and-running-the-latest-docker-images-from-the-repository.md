When Docker is installed, pulling and running the docker images is trivial:

    docker pull djbnjack/jmdocker
    docker run --net=host --name="jobmanager" --rm=true -it djbnjack/jmdocker

* `--net=host` is there so we do not have mess with containing networking (yet).
* `--name="jobmanager"` gives the running container a friendly name (optional).
* `--rm=true` deletes the running container when it is shut down.
* `-it` runs the container interactively.


