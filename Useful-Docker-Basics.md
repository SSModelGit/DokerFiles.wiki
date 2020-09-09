# Dive in
The best way to get used to Docker basics is to muck around with it a bit. The structure followed will be to:
1. Pull an image and instantiate it for a quick trial.
    1. Work within the image for a bit to learn its capabilities and limitations.
    1. Learn how Docker can interact with running images.
2. Get an overview of what images, containers, etc., are.
3. Finish off with a brief cover of standard commands in Docker.

This page covers info that is independent of the host OS. 

## Quick Trial
Start by pulling the image we'll use for a trial. Since the class image is in Ubuntu, the trial image used will be for that too.
```bash
docker pull ubuntu:bionic
```
The output should be as follows:

![Terminal output of pulling Ubuntu Bionic Docker image](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/qt_pull_bionic.png)

Now, _instantiate_ a container from that image, using `docker run -it --network host -v trialV:/trialV:rw ubuntu:bionic`. The output should be similar to what is shown as well. Note that the header to your terminal has changed to something different now. Keep in mind now that your terminal is completely occupied by the Docker container - unless you exit the Docker container, or use something like `tmux` to place it in the background, your terminal is now 'hosting' the Docker container.

![Terminal output of instantiating container](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/qt_instant_container.png)

Let's play around and see what is possible inside the container. In general, Docker images tend to not have any package lists to reduce their size, so if you want to download anything, the first step would be to update your lists: `apt-get update`. (Side note: Most Docker images, like the one we're using right now, default to `root` privileges; `sudo` is also typically not installed, which can be annoying permissions-wise. Our class image doesn't do that, so don't worry if you don't follow this.) The result should look like this - we can pull and update package lists from the internet, meaning our network connectivity is good.

![Term. output of running apt update in container](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/qt_apt_update.png)

First, let's make a little file. A classic way is to run the command below - check the contents afterwards by using `cat demo.txt`. The output should just have the line 'Quick Trial Time', sans quotes.
```bash
echo "Quick Trial Time" >> demo.txt
```

A typical action inside a container is to download a repo from GitHub for work. For that, we need `git` - so let's install that. We'll also want an editor later, preferably with GUI, so let's install `emacs` as well. `apt-get install git emacs` - this is essentially the same as operating in a standard Ubuntu terminal. Your terminal output should be similar what's below:

![Part of term. out. when running apt install command in container](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/qt_apt_install.png)
(and more, truncated for brevity ...)

`git` is ready, but before doing `git clone`, let's move into a location with memory persistence. Run `cd trialV` - the little blurb thing in terminal should change to `trialV/` as well now. We went here because unlike the rest of the container, `trialV/` is actually a folder mounted from a volume, and hence it will persist in system memory even after the container and image is deleted (more will come on this later). Now, let's clone a repo - either pick one yourself, or otherwise, just use this one:
```bash
git clone https://github.com/SSModelGit/DokerFiles.git
```
(Replace the actual URL with the repo you'll be cloning).

`cd` into that cloned folder now. A quick edit to the README might be nice, so let's use Emacs for that - `emacs README.md`. Instantly, a problem occurs - there's no way for Docker to normally use GUIs, since it's just a container service! Because of that, the editor has defaulted to terminal-display mode. You can go ahead and make edits if you'd like, but afterwards, exit the editor using `CTRL-x CTRL-c`. GUI  display issues are common to Docker, but it's not always nice to work within terminal. The class image & provided commands (explained in the Class-Specific Info page) will help you get around this, so you shouldn't have to worry about that, but that's one of the reasons why we ask you use the commands provided.

Now, let's leave the Docker terminal alone for a bit. We can look at the status of Docker containers from the outside as well. Open up a new terminal, and run `docker ps`. This will give information on all the running containers - you should see something like follows:

![Checking container status via docker ps](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/qt_init_docker_ps.png)

There's a fair bit of information here, most self-explanatory. Some interesting points: if you don't specify the container name upfront, Docker will generate a name itself, and there's no standard naming method. When you need to refer to containers later, like we'll do in a second, you'll see that this becomes quite annoying. Before that, though, let's look at some more interesting things. 
 * Run `docker images` to see what images you've installed. The information isn't fascinating per se, but it's good to know how many images you have downloaded, since they take up space.
 * Run `docker volume ls`. Volumes are pieces of persistent memory managed by Docker itself, so using `docker volume ...` commands are good ways to interact with them outside of the container itself.
 * Finally, run `docker ps -a`. There, you'll see all the containers you've instantiated, both active and not. For those of you who were in QEA, you might see a staggering about of containers, because in QEA's NEATO module some of the commands used to keep making new containers on your computer indiscriminately.

You might've noticed already - there's an issue of how many processes can run in one terminal window at once. When we ran `emacs README.md`, the entire window was occupied by Emacs. This isn't terribly useful, but there are several ways around it. One is to use `tmux`, but a more basic way is `docker exec`. From your second terminal (that isn't running Docker), run the command below. The result should look like when you first instantiated the container. You can now run one more process from within this container.
```bash
docker exec -it <container-name> bash
```
Replace `<container-name>` with the name of your container. If you don't remember, use `docker ps` to pull it up again. See why not having standard names gets annoying?

Let's investigate the hierarchy between terminals:
 * Exit by either pressing `CTRL-d` or by just entering `exit` into the terminal. Check the terminal window of the original Docker process - it will remain unaffected. 
 * Enter the terminal again using the `docker exec ...` command once more, and now run `emacs /trialV/README.md`. Now, head to original Docker terminal, and exit there. You'll see that all the additional entrances - in this case, your second terminal in Docker - will completely exit. 

Terminals that enter a container via `docker exec` will be forced to stop their processes and exit when the terminal that started the container is exited. This is because the container has shut down, and all processes have been closed as well. Be careful when you exit the main terminal, because it will _not_ ask for confirmation to save work before closing down.

The final act of this quick trial is checking memory persistence, in two parts: 
* Restart a container by running the command below - the result will look like when first entering.
  * Check the contents of the terminal by running `ls`. You'll see that the little file we created at the beginning, `demo.txt`, is there. Running `ls /trialV/` shows that the git repo we cloned is there as well.
  * As long as the container remains, the memory in it will not be deleted.
  * Exit
```bash
docker start -ai <container-name>
```
* Now, start a different container using the command from earlier (listed below).
  * Perform the same checks of contents as before. You'll note that the `demo.txt` is not there, but the contents of `/trialV/` remain unchanged.
  * The image will always be unchanged regardless of what we do inside the containers, so when we make a new container, it will start afresh with the contents of the image _only_. This is useful many times, but also problematic for saving work. But, the volume is like a separate piece of memory attached to the container - so unless you remove the volume, the memory in it will always remain.
  * This will hold true if we delete the container(s), and/or delete the image itself, but not the volume. The container will lose any data not stored within a volume or mounted folder (from the host machine), but will not store anything else.
```bash
docker run -it --network host -v trialV:/trialV:rw ubuntu:bionic
```

We've now finished the quick trial. A lot of information was just thrown at you, and the next sections are meant to list it out again, cleanly. Before moving on, clean your Docker setup. None of the things you made here are necessary for the class, so feel free to delete as listed here.
* To delete a Docker image, you first need to delete all containers that were instantiated from it. Docker volumes have no such restriction. To remove a container, use the following command. For `<container-id>`, you can either use the Container ID or Container Name that comes up when you run `docker ps -a`. (You also can't remove running containers, so stop those first)
```bash
docker rm <container-id>
```
* To delete an image, use either its `<repository>:<tag>`, or its Image ID, like follows:
```bash
docker rmi <image-id>
```
* To delete a volume, use its Volume Name.
```bash
docker volume rm <volume-name>
```
## What are ...?
We blitzed through explanations of images, containers, and volumes/mounts, but it was confusing and scattered. [This page](https://github.com/SSModelGit/DokerFiles/wiki/What-are-...) is meant to detail that again.
# Basic Commands
Docker, like many tools, has a vast array of possible command-line tools. It turns out we generally only need to use a few. Here is a [list of commands](https://github.com/SSModelGit/DokerFiles/wiki/Basic-Commands) that may be useful.