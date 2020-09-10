# List of Useful Commands
If the below commands don't help you, take a look at possible commands via `docker --help`.
## Images related
* `docker pull <image-name>`
  * Image name structure is discussed in the [_What are..._](https://github.com/SSModelGit/DokerFiles/wiki/What-are-...) section.
* `docker images` (or `docker image ls`)
  * Lists the images currently downloaded.
* `docker rmi <image-name>` or `docker rmi <image-id>`
  * Remove the specified image. You can remove multiple images at once, by `docker rmi <image1-name> <image2-name>`. If you've manually built an image, be careful, because sometimes images can depend on other images, so  in those cases order matters.
  * Cannot remove an image if a container instantiated from it has not been yet deleted.
## Container related
* `docker run -it <image-name>`
  * Instantiate a container from specified image. Further options are discussed in the [_First Time Instantiation_](https://github.com/SSModelGit/DokerFiles/wiki/Class-Specific-Info#first-time-instantiation) section of _Class Specific Info_.
* `docker ps`
  * List active containers.
* `docker ps -a`
  * List all instantiated containers.
* `docker start -ai <container-name>` or `docker start -ai <container-id>`
  * Re-start a stopped container with specified name in foreground. It cannot be used to instantiate containers or re-start running containers.
* `docker exec -it <container-name>`
  * Enter an active container from a different terminal without overriding currently running processes within container. Exiting this session will have no effect on the main session.
* `docker stop <container-name>`
  * Kindly stop the container. If the container has a hang-up for some reason and does not shutdown within a grace period (a process is forcing it to stay open and ignore the SIGTERM signal, etc.), it will escalate to a kill command, forcefully shutting down the container.
* `docker kill <container-name>`
  * Forcefully shutdown the container via a SIGKILL command.
* `docker rename <container-name> <new-container-name>`
  * Rename a container's name to a new name.
* `docker rm <container-name>`
  * Remove a specified container.
## Mount/Volume related
* `docker run ... -v <mount-path>:<container-path>:<permissions> ...`
  * The `-v` commands specifies a mount in the container instantiation.
  * `<mount-path>` is the absolute path to the file/folder to be mounted. If it is a folder on the host system, use the absolute path (ex. `/home/$USER/Documents/`). If is a volume, just use the volume name.
  * Likewise, `<container-path>` is the path to the folder where the mounted folder will be accessed. If you want to access your mounted folder within container at `/home/mounted/`, then just use that. Docker will create the appropriate folder if it does not yet exist.
  * `<permissions>` refers to how much the container can do with the mounted folder.
    * `rw` means the container can read and write to the mounted folder - full edit access.
    * `ro` means read-only.
* `docker volume create <volume-name>`
  * Create a volume without attaching it to a container.
  * Note that when you tell Docker to mount a volume `v` to a container, if `v` does not already exist then Docker will create one automatically.
* `docker volume ls`
  * List existing volumes. Volumes that are not currently attached to a container are also listed as well.
* `docker volume prune`
  * Remove all unused (unattached) volumes.
* `docker volume rm <volume-name>`
  * Remove specified volume.