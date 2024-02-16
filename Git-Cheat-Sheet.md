## How to Install Git

### macOS
One of the easier ways to install git on macOS is by using Homebrew:
1. Install Homebrew if you haven’t already, [refer to this documentation](https://brew.sh/).
2. Install Git using this command:

```
brew install git
```
3. Run this command to see if you have successfully installed Git:

```
git version
```

If you want to avoid using Homebrew, please refer to [this documentation for alternatives](https://git-scm.com/download/mac).

### Windows

Download the Git for Windows Installer from https://gitforwindows.org/.
Follow the installation steps until it is completed. During installation, choose Git Bash (we will use Git Bash for learning purposes, however, you are free to choose other options).
Open Windows Command Prompt or Git Bash, then run this command to see if you have successfully installed Git:
```
git version
```

### Linux
If you are using Ubuntu or other Debian-based distro, use this command to download and install Git:
```
sudo apt install git-all
```
If you are using other distros, please [refer to this documentation](https://git-scm.com/download/linux).