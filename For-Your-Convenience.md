# Make Your Life Easier Please
Remember, the convenience commands are, in the end, purely optional. But, for additional ease of use, we've made a couple handy aliases available to use in the `ca-dock-setup.sh` file. Download it by running the following command in terminal (**not in a Docker container, but on your regular machine!**):
```bash
cd /location/of/your/choice
wget https://raw.githubusercontent.com/SSModelGit/DokerFiles/master/comparch/ca-dock-setup.sh
```
The result of running those commands should look like this: (you don't need to download it to the ~/.local/bin, but it _is_ a nice place to download to)
![Result of running wget to download the convenience aliases](https://github.com/SSModelGit/DokerFiles/blob/master/comparch/docs-imgs/wget_convenience_script.png)

Now that you've downloaded it, whenever you want to use the aliases within, source that in terminal. That's done by running the following (ideally, it has no output):
```bash
source /the/file/location/ca-dock-setup.sh
```
That can get a bit cumbersome, so you can also add that to your terminal's `~/.bashrc` file, by running the below code (also ideally without output). Then, every time you open a new terminal, the convenience aliases are auto-sourced for you.
```bash
echo 'source /the/file/location/ca-dock-setup.sh' >> ~/.bashrc
```

The following aliases are stored:
- `ca-start`: Initializes the Docker image as a container the first time it is used. This alias takes care of mounting a volume for storing your work onto the container, located in container at `/home/comparch/volume`. Additionally, it will:
  - Mount the home directory of the host machine and the device ports to the container in secure locations.
  - Give the container network access (to do updates and run commands like `wget`).
  - Most importantly, it will connect the display of the container to the host machine, letting GUI programs like `GTKwave` run without issue.
- `ca-run`: Restarts the container after it has already been initialized. This actually is the simple command `docker start -ai ca-work-20`, but it's easier to alias rather than rewrite every time.
- `ca-join`: Likewise, rather than run `docker exec -it` and so on to rejoin a running container session, it's been aliased as `ca-join`.

These commands aren't necessary, but the intent is that by structuring and running the Docker container in this manner, it's easier to avoid issues of accidentally deleting work, GUI opening, and host machine folder acccess.