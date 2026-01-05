In order to install software for the class on a **Chromebook** you need to 

1. enable the Linux system on the Chromebook and (You can check [How to enable Linux on your Chromebook (and why you should)](https://www.zdnet.com/article/how-to-enable-linux-on-your-chromebook-and-why-you-should/) to enable Linux.)
2. install Visual Studio Code  
3. follow our special instructions for **Anaconda Python distribution on ChromeOS** below

Many of the instructions come from [Learning with VS Code on Chromebooks](https://code.visualstudio.com/blogs/2020/12/03/chromebook-get-started) (December 3, 2020) by Alessandro Segala [@ItalyPaleAle](https://twitter.com/ItalyPaleAle).

-----

The **ChromeOS installation instructions** can be found in the standard [Setting up the Environment for the Class](https://py4phy.github.io/PHY432/modules/setup_unix/environment_installation/) page.

-----

## Enable Linux
We found that you can enable Linux on Chromebook, and it will just work as a Linux system.
Please follow the instructions [to enable Linux](https://code.visualstudio.com/blogs/2020/12/03/chromebook-get-started#_enable-linux-on-your-chromebook).

In summary (more detail at the link above)
1. open your system's Settings
2. look for Linux (Beta) on the sidebar 
3. turn on Linux support: Follow the instructions on screen to configure the Linux environment (for most people, accepting the default values should be enough). Your Chromebook will then download the tools to create the Linux environment and configure it for you.
4. Once the Linux environment has been set up, you'll see a new terminal window popping up.
5. In the *Terminal*, run the following commands to install some needed Linux packages
   ```bash
   sudo apt-get update
   sudo apt-get install -y gnome-keyring
   ```

### Installing additional packages

You *should* have the `bash` shell and `git` already installed. If you find that something is missing, you can install it later with `sudo at-get install PACKAGE_NAME`. 

For example, if `git` is missing, install it with
```bash
sudo apt-get install -y git
```
in the *Terminal*.

### Terminal app

*Terminal* is an application in the Linux folder that gives you access to the command line. It runs the `bash` shell (which is what we need for the class). 

Keep a shortcut for *Terminal* handy.

(You can also run *Terminal* inside VS Code although we commonly open it as a separate application.)

## Install Visual Studio Code

Follow [Install Visual Studio Code](https://code.visualstudio.com/blogs/2020/12/03/chromebook-get-started#_install-vs-code) for all instruction.

## Anaconda Python Distribution on ChromeOS

Because ChromeOS only reserves a relatively small virtual disk for Linux we will *not install the full Anaconda installation*. Instead we install the small [miniconda installer](https://conda.io/projects/conda/en/latest/glossary.html#miniconda-glossary) and then only install the packages that we need for the class. But you can easily install any other packages that you might need yourself.

### (1) Install miniconda

We generally follow the original [installation instructions for Linux](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html) but we will manually download the installer because we cannot easily transfer a downloaded file from Chrome's download folder to the Linux system.

1. Open the *Terminal*.
2. Create a download directory in your home directory
   ```bash
   cd
   mkdir -p Downloads
   ```
3. Change to the Download directory
   ```bash
   cd Downloads
   ```
4. In your Chrome web browser: Obtain the **download link** for latest **Miniconda3** installer:
   1. Go to the [miniconda Linux installers](https://docs.conda.io/en/latest/miniconda.html#linux-installers) page. 
   2. Find the latest Python version (e.g., 3.10). 
   3. Look for the name **Miniconda3 Linux 64-bit**. 
   4. **Copy the link** (E.g. in Chrome, hover over the [Miniconda3 Linux 64-bit](https://repo.anaconda.com/miniconda/Miniconda3-py310_22.11.1-1-Linux-x86_64.sh) entry and from the context menu choose ''Copy Link Address''.) 
5. In Terminal: type `wget` and then **paste the URL**: it should look like the following (but your link may be different)
   ```bash
   wget https://repo.anaconda.com/miniconda/Miniconda3-py310_22.11.1-1-Linux-x86_64.sh
   ```
   Execute the `wget` command. You should see download progress.

   (`wget` downloads from the commandline instead of using the browser.)
6. You now have the installer file `Miniconda3-py310_22.11.1-1-Linux-x86_64.sh` in your Downloads directory (your name may be different but always start with "Miniconda3-"). Run the installer with
   ```bash
   bash Miniconda3-*-Linux-x86_64.sh
   ```
   * Press Enter to review the license agreement. Then press and hold Enter to scroll.
   * Enter “yes” to agree to the license agreement.
   * Use Enter to accept the default install location. (It will show something like `/home/YOUR_USERNAME/miniconda3`.)
   * The installer prompts you to choose whether to initialize Anaconda Distribution by running `conda init`. Enter “yes”.
   * The installer finishes.
7. Close and reopen *Terminal*.

   (You need to open a new Terminal so that the changes can take effect that the installer made so that all conda packages are found.)   

You can delete the miniconda installer unless you want to later re-install.

### (2) Install Python packages for the class

We need a number of packages. In the following we install all of them at once but if you have issues with the process timing out then execute each installation separately.

In the Terminal, run
```bash
conda install numpy pytest matplotlib scipy ipython jupyter ipympl pytest-timeout
```
