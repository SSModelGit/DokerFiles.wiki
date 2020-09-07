Welcome to the DokerFiles wiki!

The documentation on Docker-related info for Olin's Fall 2020 CompArch class is located here.

Currently written and maintained by: Shashank Swaminathan

# Using Docker for Computer Architecture at Olin

Think of Docker as a faster alternative of VMs. The benefits it provides is similar - for example, when things break inside Docker, it doesn't also break your computer. Critically, Docker has **_images_**, pre-packaged virtual computer environments with packages already installed and ready to go. It's possible to build images to do a variety of tasks; for the class, we've setup an image with all the required programs, plus some editors, so that you can hit the ground running. The purpose of this wiki is to help you do just that - and if you still end up falling, don't hesitate to reach out to a NINJA for help!

We're currently able to support using Docker on either Linux or Windows. The documentation has been updated to reflect that as well. If something is not denoted as OS-specific, assume that it applies for both systems. Using Docker will require a bit of terminal knowledge; Windows users should use PowerShell or similar shells. **We will not cover usage for Macs**, because the native Docker client for Macs isn't useful for our purposes. If you _do_ want to pursue the Mac direction, take a look either into Docker Desktop in conjunction with `osxfs`, or into Docker Toolbox.

## Install Docker
For those of you who do not already have Docker installed, head here: https://docs.docker.com/engine/install/.
### Check your installation!
Even for those of you who installed Docker in the past, this is an important check. Make sure you can run `docker run hello-world:latest` in terminal without error. You should get some kind of informational message / standard hello world stuff,  without error. If you do, go make sure you've done everything in the [Post-Installation Steps](https://docs.docker.com/engine/install/linux-postinstall/) on the Docker site. The convenience scripts made for the class assume that you've done these, and it makes interacting with Docker in terminal that much nicer.

## Wiki Pages
With Docker installed, explore the Wiki at your leisure! Note that you could just skip to the Class Specific Info. The 'Basics' page is there to help ease you into the Docker workflow and answer questions you may have up front, but it's not necessary.
* [Useful Docker Basics](https://github.com/SSModelGit/DokerFiles/wiki/Useful-Docker-Basics) (wip)
  * [What are images, containers, ...](https://github.com/SSModelGit/DokerFiles/wiki/What-are-...) (wip)
  * [Basic Commands](https://github.com/SSModelGit/DokerFiles/wiki/Basic-Commands) (wip)
* [Class Specific Info](https://github.com/SSModelGit/DokerFiles/wiki/Class-Specific-Info)
  * [Convenience Commands](https://github.com/SSModelGit/DokerFiles/wiki/For-Your-Convenience)