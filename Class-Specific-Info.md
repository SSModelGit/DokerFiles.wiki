# Running the Class Docker image
[Note: This page does **not** require knowledge from the Docker Basics section. This page just covers what you need to know to run and interact with the image provided for the class, so that you can use it effectively as a development environment.]

We've made an image for you to use for this class! To start using it, pull it from Docker Hub, essentially the GitHub for Docker, using the command below. If you manage to break your copy of the image somehow, you can also use this command to pull a new fixed version of the image.
```bash
docker pull sswaminathan235/olin:comparch
```
The result should look like this:

![Image of terminal output after pulling the class Docker image](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/docker_pull_image.png)

To verify that you've downloaded the image, you can use the `docker images` command like shown in the screenshot below:

![Image of terminal output after running docker images command](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/docker_images_verify.png)

The first time you 'run' a Docker image, you're actually instantiating one version of it in what's called a container. Think of a container like a simple virtual machine, and the image as the machine's starting point. The container instantiated will contain all the stuff packaged into the image. You can enter and exit the container as you wish; create, edit, and compile programs within; push internal repos to GitHub; and even break it. Through all this, the image will remain untouched and unchanged, i.e. changes to the container will remain separate from the image. It's a convenient abstraction, but it also means that every time you simply run an image, it creates a new container, a new simulated machine - and by default, each container's memory is separate. This leads to an important distinction: **instantiating** the container, and **restarting** the container. (For those worrying about how memory is handled, fret not - we'll get to it in the section on Mounts). Because the commands for instantiation, restarting, and general cleanup can be tedious to remember, we've included convenience commands to take care of that. Just know that they exist for now, they'll be explained at the end of the page.

## First Time Instantiation
Container instantiation is important, because it gives the chance to define a lot of container settings that cannot be changed post-instantiation. To start off, below is the command needed in Linux to instantiate the class Docker image for the first time. We'll break it down next.
```bash
docker run -it --network=host --privileged \
-e DISPLAY=$DISPLAY -e QT_GRAPHICSSYSTEM=native -e HOME=/home/comparch --workdir=/home/comparch/volumes \
-v caV:/home/comparch/volumes -v "/home/$USER/:/home/comparch/host/:rw" \
-v "/media/$USER/:/media/$USER/:rw" -v "/dev/:/dev/:rw" -v "/tmp/.X11-unix:/tmp/.X11-unix" -v "/etc/timezone:/etc/timezone" \
--name=ca-work-20 sswaminathan235/olin:comparch
```
If you're in Windows, open up PowerShell, and run the below command instead. Remember to change the placeholders `<your-ip>` and `<username>` to match what you have on your system (i.e. the IP and username on your machine). 
```bash
docker run -it --network host -e DISPLAY=your-ip:0.0 -e HOME=/home/comparch -e QT_GRAPHICSSYSTEM=native --workdir=/home/comparch/volumes -v caV:/home/comparch/volumes -v C:\Users\username\Documents:/home/comparch/host --privileged --name=ca-work-20 sswaminathan235/olin:comparch
```
Running the command should give the output shown in the image below (regardless of system):

![Image of terminal output after instantiating container via command above](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/container_instantiation.png)
As stated, you can safely ignore the warnings for now - unless you plan on using the MARS MIPS Simulator, there won't be any issues.

Now, let's breakdown the command's parts:
* `docker run -it`: Run the image interactively, so that we can actually enter and type commands, treat it like a regular computer.
* `--network=host`: 
* `--privileged`: Give the container a lot of access to the host machine without worrying about privileges. This actually **removes** the benefit of isolation, so feel free to remove it if you please. However, in case you are trying to access USB ports or such from within a container, this makes your life much easier.
* `-e DISPLAY=$DISPLAY -e QT_GRAPHICSSYSTEM=native -e HOME=/home/comparch --workdir=/home/comparch/volumes`:
  * The `-e` flag means that you're setting an environment variable, like the `USER` variable.
  * In this case, we're setting variables to dictate what display settings to use, set our home directory to `/home/comparch/`
  * The `--workdir` is another nice command that sets where the container will start up in. We have it in the `/home/comparch/volumes` folder.
* `-v caV:/home/comparch/volumes -v "/home/$USER/:/home/comparch/host/:rw"`
  * The `-v` flag is for mounting a volume or host folder onto the container. It's discussed more in the following section.
  * These mounts are for memory - a volume to store work, and access to your regular home folder if you ever need it.
  * You can change the mounted folder to what you prefer (from `/home/$USER/` to the folder of your choice). However, the folder you're mounting needs to already exist.
  * Unless you really want to, hold off on changing the volume name (`caV`).
* `-v "/media/$USER/:/media/$USER/:rw" -v "/dev/:/dev/:rw" -v "/tmp/.X11-unix:/tmp/.X11-unix" -v "/etc/timezone:/etc/timezone"`
  * Convenience mounts for handling ports, media devices like USBs, display ports, and internal time zones.
  * Because of how filesystems work, similar mounts are not made in the Windows-specific command. This means containers in Windows started via our provided command can't access USB ports. The displays will still work.
* `--name=ca-work-20`: This sets the name of the container. This is important - when you access the container later, you'll use this name. Similar to the volume name, try and hold off on changing the name - the convenience scripts assume that you use this name.
* `sswaminathan235/olin:comparch`: The name of the image used as the container's base.

Once inside, you'll notice access to a few programs like Emacs, IVerilog, and GTKWave. You should be able to call them from the command line like you would outside of the container.

### Mounts
How does one store data? Well, as long as the container is not deleted, any changes made within it will persist between sessions. However, once you delete the container all the data is lost. This almost ruins the niceness of Docker - but fear not, volumes and mounts exist!

Mounts allow you to access parts of your computer from within the container, with all other aspects of isolation intact. This means if you mount a folder from your computer to the container, you'll be able to see the contents of that folder within the container. And, if you set your permissions right, you can even create/edit content within that folder. 
* In the instantiation command above, it mounts the home directory of your computer.
* You can then access all folders and subfolders within your home directory from within the container. 

**Don't do your work in this, though!** All changes made to the home directory will stay even after you delete the container, meaning you could truly break your computer from within the container! The mount exists just as an easy for you to transfer files when necessary.

Where to work then? We advocate using _volumes_.
### Protecting Work &#8594; Volumes!
Volumes are spaces set aside by Docker within your computer that aren't accessible by anything on your main computer, and vice versa. As long as the volume itself isn't deleted, the data on it persists; deleting attached containers does not delete the volume. 
* Volumes created to be attached to a container will persist even after that container is removed.
* Containers can be connected to existing volumes, letting later containers view information created by older containers. 

This means any work you do on a volume from a container will stay, even after you break and delete the container - and without the risk of destroying your main system! And of course, that means **don't delete your volume unless you're absolutely positive that you're okay with losing all the stored data**.

Do remember that volumes only retain the files saved inside them. When you install additional packages inside the container, those packages aren't saved by default within the volume, and so will be removed along with the container. The next time you instantiate the container, you'll have to reinstall your desired additional packages. 
* Example: While working in the container, you store your work in the mounted volume named `caV`. You preferred Atom as an editor, so you installed that within the container as well via `sudo apt install atom`. After a while, you finish your work within the container, and upon exiting, you delete the container. Later, you make a new container and mount the `caV` volume once more. You'll be able to access the data stored in volume from the previous container; however, Atom is no longer installed.

## Exiting the Container
A simple task - simply type `exit` in terminal, and you'll return to your regular terminal session. Generally, terminals have indicators of what user is using the terminal, and after exiting, you should notice a change here, like below.

![Image of terminal output after exiting container](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/exit_container.png)

## Restarting the Container
As mentioned earlier, as long as the container is not deleted it will retain its state/data from the previous session. Hence, it's quite useful to know how to re-enter an exited container. The command for this is rather simple, as well:
```bash
docker start -ai ca-work-20
```
It's fairly self-explanatory: the `ca-work-20` is the container name, and the `-ai` tells Docker to start the container in an interactive mode with all the terminal outputs attached (i.e. made visible).

# Additional Tips for Living in the Container
For the most part, it's the standard terminal-based Ubuntu experience. `cd` around to folders, `ls` to see what's happening inside, use editors to access and change files (Vim and Emacs come pre-installed). Since the image is an Ubuntu environment, you can use `apt-get` commands to install additional programs. For example, if you don't like the provided editors, install Atom or VS Code using their command-line methods (though Atom has been verified to work in the class image, we didn't include it in the image default, for no particular reason). For clarity's sake, a quick rundown of the image's default file structure is shown below - it assumes you used the initialization command above / alias in the convenience script:
```
[/home/comparch/]
+-- .bashrc
+-- Mars4_5.jar
+-- .wget-hsts
+-- .tmux.conf
+-- installs/
|   +-- gtkw/
|   +-- iverilog/
|   +-- verilator/
+-- host/
|   +-- [contents of home folder of host user]/
+-- volumes/
|   +-- [contents of volume attached]/
```
You can ignore the `installs/` folder, as it just contains the source code for building the base programs.
## Changing folder permissions
Occasionally, you might run into an issue where you're not given permission to edit a folder. Most of the time, it's best to listen and not edit the folder. However, in Docker, it turns out that sometimes folders in the home directory (i.e. folders whose locations are `/home/comparch/<something>`) also give permission issues. You _should_ have permission to edit these folders, and so to fix the issue, follow the steps below:

Say a folder is not letting you edit its contents, like in the image below (here, we apparently don't have permission to edit the `volumes` folder).
![Example of permissions issue](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/chown_ex_issue.png)

1. `cd ..` to the parent folder, like so. Run `ll` in terminal to see the permissions - note in the image below `volumes` has permissions `root:root`.

![How to move around to parent of problem folder](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/chown_ex_mvmt.png)

2. Change permissions via the command below. Run `ll` again in terminal to confirm the change.
```bash
sudo chown -R comparch:comparch <folder-name>
```
![Fixing the permissions via chown](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/chown_ex_fix.png)

And that's it!

## Using tmux
Running Docker in terminal is like SSH-ing into another computer; in particular, the Docker session occupies the entire terminal window. This can become a pain - you can only run one program from the terminal window, so now you can only run one process within your Docker container? There are ways around this, namely the `docker exec -it ...` command explained in the [Basic Commands](https://github.com/SSModelGit/DokerFiles/wiki/Basic-Commands) page. However, there's another method: using `tmux`.

`tmux`, or Terminal Multiplexer, is a convenient method of running several processes in one terminal session. For that purpose, the class Docker image comes with `tmux` by default. It also comes with a configuration file, provided by Adjunct Professor Jon Tse! Read more about it at [his personal site](https://www.jontse.com/notes/tmux.html).

Beyond this, the current documentation writer cannot provide help on `tmux`, as they are also unfamiliar with it. Apologies.

## Using GUIs (Version Specific!)
The GUI displays depend on your computer running an XServer. Most Linux distributions ship with that running as the display manager, but Windows does not, causing the version difference.
### Linux
The container should be able to display GUIs via your machine's display manager by default, if you use the previously provided commands / convenience aliases. If, for some reason, the GUIs are still not displaying, it's likely because the `xserver` is acting up. (It's still working, but it's over-zealously blocking local connections, which we don't need right now). You can brute-force the display to work via `xhost`. To do so, run the following command in terminal before starting the container up:
```bash
xhost +local:
```
The output should be the following:
```
non-network local connections being added to access control list
```
Though it is a safe method, if you'd like, after exiting the container, run this in terminal:
```
xhost -
```
This will prevent internal computer connections from accessing your display manager, and will have the following output:
```
access control enabled, only authorized clients can connect
```
### Windows
The main issue with Windows is that rather than having a finicky XServer, there simply isn't one. While installing it, it's also possible to ensure that the problems in Linux don't appear, so all you have to do is install an XServer well. Rather than write up our own documentation, there's existing and easy to follow documentation out there. [This tutorial](https://cuneyt.aliustaoglu.biz/en/running-gui-applications-in-docker-on-windows-linux-mac-hosts/) covers a lot of material, but just jump to the **For Windows** section (the first one), and follow it through the settings customization of your XServer application. With that, you're all set! Just use the command provided, and make sure to replace the `<your-ip>` tag with your IP.
# Convenience Commands
The convenience commands provided are meant for Linux systems. None have been made for Windows yet.

Aliases are convenient ways of essentially hotkey-ing short word commands to more complex ones. For example, by default Ubuntu provides the alias `ll` for `ls -alF`. This means that normally, when you type `ll` into a terminal, it is interpreted as `ls -alF`, but that extra effort is removed for you. Likewise, the convenience commands we provide are aliases that shorten the commands you need to run the class container. For more information on how to use them, head [here](https://github.com/SSModelGit/DokerFiles/wiki/For-Your-Convenience).