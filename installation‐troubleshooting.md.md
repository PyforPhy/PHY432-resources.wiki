Installing a complex scientific computing environment or a diverse set of laptops is very challenging. Even though [our instructions](https://pyforphy.github.io/PHY432/modules/setup_unix/environment_installation/) work for most students, there are many ways in which something can not quite work the way as expected.

This page collects notes and recipes on **trouble shooting** (or "debugging" as we say) the installation process. 

For additional help see also SoftwareCarpentry's [Configuration Problems and Solutions](https://github.com/swcarpentry/workshop-template/wiki/Configuration-Problems-and-Solutions).

# Windows 10
## `pip` or `python` are not found in git-bash
### description
You opened git-bash and try to run the command
```
python --version
```
or
```
pip install vpython
```

but you get an error such as _bash: python: command not found_ or _bash: pip: command not found_.

### solution
We are adding additional information to your bash shell startup file so that Anaconda will be found.

This solution assumes that **you installed Anaconda3 in the [default location](https://docs.anaconda.com/anaconda/faq#what-is-the-default-path-for-installing-anaconda)** — if _you_ changed the location in the installation process then you will have to change the content of the `MYCONDA` variable below to use your custom location.

1. open git-bash
2. type 
   ```bash
   cd
   echo $HOME
   ```
   (always hit RETURN after typing a command)

   You should see output such as `/c/Users/YOUR-USERNAME` (where "YOUR-USERNAME" stands for your user name, e.g., "alice", "bob", or "dvader")
3. type exactly
   ```bash
   cat >> $HOME/.bash_profile << 'EOF'
   # PHY432 bash startup for local Anaconda
   MYCONDA="$HOME/Anaconda3"
   export PATH="$MYCONDA:$MYCONDA/Scripts:$MYCONDA/Library/bin:$PATH"
   unset MYCONDA
   EOF
   ```
4. close git-bash
5. open a new git-bash (this is important so that the changes take effect)
6. type
   ```bash
   which conda
   ```
   Should print something like `/c/Users/YOUR-USERNAME/Anaconda3/Scripts/conda`.

Then try out again to run `pip` or `python`.

### explanation
Newer versions of [Anaconda do not add themselves to the Windows PATH](https://docs.anaconda.com/anaconda/install/windows/) anymore. The installer for Anaconda3 now recommends users by default to NOT add anaconda path to Windows PATH environment variable and thus our installation instructions for windows lead to an installation with Anaconda3 not immediately accessible from the command line.

### If the above did not work...
The solution assumed that Anaconda3 was installed in your home directory `$HOME/Anaconda3`. This might not be the case and then this path needs to be changed.

Check that there's an Anaconda3 installation:
```bash
ls $HOME/Anaconda3
```
should show a bunch of files. If you get *ls: cannot access '/c/Users/YOUR-USER-NAME/Anaconda3': No such file or directory* then your installation is in a different place.

You must find out where that is and then use *that* path in `MYCONDA` above.


## start `atom` from the git-bash commandline
### Description
It should be possible to launch the `atom` editor from bash in git-bash like
```
atom new.py
```
Instead it gives an error that `atom` cannot be found.

### solution

#### Install the `atom` command

The Atom menu bar has a command named *"Install Shell Commands"* which installs the `atom` and `apm` commands, as described
under [Opening a File](https://flight-manual.atom.io/getting-started/sections/atom-basics/#opening-a-file)
Run the command and provide your system administrator password if requested.

#### Modify git-bash startup file
You need to add the directory where the `atom` command resides to your `PATH` environment variable so that bash can find it.

First you need to find the location of atom:
1. Right click on your atom icon where you usually open the atom editor and click *Properties*
2. Copy *Start in directory*; it looks like this

   ```
   start in:  C:\Users\YOURNAME\AppData\Local\atom\app-X.Y.Z
   ```
    where YOURNAME is your username and X.Y.Z is the installed version.
3. Transform into a UNIX path:
   * backslashes to forward slashes: `\` to `/`
   * `C:` becomes `/c`

   It should look similar to

   ```
   /c/Users/YOURNAME/AppData/Local/atom/app-X.Y.Z
   ```
   (still using YOUR file path!)

Then add it to your bash start up file:

1. open git-bash
1. Execute the command below but make sure that the line starting with `MYATOMDIR` contains your transformed path!

   ```bash
   cat >> $HOME/.bash_profile << 'EOF'
   # PHY432 add atom to PATH for git-bash
   # see https://github.com/PyforPhy/PHY432-resources/wiki/installation-troubleshooting
   MYATOMDIR="/c/Users/YOURNAME/AppData/Local/atom/app-X.Y.Z"
   export PATH="$PATH:$MYATOMDIR"
   unset MYATOMDIR
   EOF
   ```
2. close your git-bash terminal
3. open a new git-bash terminal
4. try to run

   ```bash
   atom new.py
   ```

   It should open an empty file in `atom`.

#### Sources
* [How to Open Atom in Git Bash (Windows 10)](https://cmiaral.com/how-to-open-atom-in-git-bash-windows-10/)
* StackOverflow: [Open Atom editor from git shell](https://stackoverflow.com/a/37291770/)

### other workarounds
* Inside `atom`, navigate to the directory and then [Open Terminal Here](https://atom.io/packages/open-bash-git) (Open the Terminal (Mac OS X, Linux) or Git-Bash terminal (Windows) in the given directory via context menu or keyboard shortcut.)

## VPython: notebook stays blank, no box shown

The box in VPython is not visible, only a blank square. (Note: initially you look at the box side on so it looks like a gray square on black background.) 

Try  opening the notebook in the Chrome web browser instead of Explorer/Edge: Just type `http://localhost:8888` in Chrome's URL bar.

## git-bash hangs on start-up
It is possible that the startup files for the bash shell got corrupted. Try finding any of the following files in your home directory (typically `C:\Users\USERNAME`) and rename them (which inactivates them). Not all files might be present:

* .bashrc --> X.bashrc
* .bash_profile --> X.bash_profile
* .profile --> X.profile

Then try re-opening git-bash.

If it works you can then look at your X.<something> files to see if there was anything in there that might have been responsible for the problems or show them to your instructor.

# macOS

## Error 49 when running jupyter notebook
On macOS, if you get the error *OSError: [Errno 49] Can't assign requested address* you might need to use 
```bash
jupyter notebook --ip=127.0.0.1
```

# Linux

# General
The following problems can occur independent of the operating system

## Wrong conda is used

Wrong `conda` is used. Check 
```bash
which conda
``` 
in the terminal: it  should show a path in your home directory. E.g., for user "physics": 
- Windows: `/c/Users/Physics/Anaconda3/conda`
- macOS: `/Users/physics/Anaconda3/conda`
- Linux: `/home/physics/Anaconda3/conda`

Try exiting the terminal and open  a new terminal (or git bash) and try again. Changes to PATH only take effect when a new shell is opened.


