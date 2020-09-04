# Running the Class Docker image: First Time Instantiation
## Mounts
## Protecting Work &#8594; Volumes!

## Exiting the Container
## Restarting the Container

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

## Using tmux
Running Docker in terminal is like SSH-ing into another computer; in particular, the Docker session occupies the entire terminal window. This can become a pain - you can only run one program from the terminal window, so now you can only run one process within your Docker container? There are ways around this, namely the `docker exec -it ...` command explained in the [Basic Commands](https://github.com/SSModelGit/DokerFiles/wiki/Basic-Commands) page. However, there's another method: using `tmux`.

`tmux`, or Terminal Multiplexer, is a convenient method of running several processes in one terminal session. For that purpose, the class Docker image comes with `tmux` by default. It also comes with a configuration file, provided by Adjunct Professor Jon Tse! Read more about it at [his personal site](https://www.jontse.com/notes/tmux.html).

Beyond this, the current documentation writer cannot provide help on `tmux`, as they are also unfamiliar with it. Apologies.

## Using GUIs
The container should be able to display GUIs via your machine's display manager by default, if you use the previously provided commands / convenience aliases. If, for some reason, the GUIs are still not displaying, you can still brute-force the display to work via `xhost`. To do so, run the following command in terminal before starting the container up:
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
# Convenience Commands
Aliases are convenient ways of essentially hotkey-ing short word commands to more complex ones. For example, by default Ubuntu provides the alias `ll` for `ls -alF`. This means that normally, when you type `ll` into a terminal, it is interpreted as `ls -alF`, but that extra effort is removed for you. Likewise, the convenience commands we provide are aliases that shorten the commands you need to run the class container. For more information on how to use them, head [here](https://github.com/SSModelGit/DokerFiles/wiki/For-Your-Convenience).