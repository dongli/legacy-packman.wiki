# Basic Usages

## Installation

`packman` is version controlled by `git` and resides in GitHub. It is highly recommended to get `packman` by the following command:

```
$ git clone https://github.com/dongli/packman
```

Then you need to source the `setup.sh` file in `packman` directory by adding the following line into your BASH configuration file (e.g. `~/.bashrc`):

```
source <path of packman>/setup.sh
```

Please replace `<path of packman>` and login again. Now you can play with the `packman` command which is the only interface of `packman`.

Since `packman` will evolve regularly (more and more packages will be available), you can keep `packman` up to date by:

```
$ packman update
```

# Configuration File

To accommodate the situation that many users use one account in the server, `packman` can not assume a fixed location to install packages and fixed configuration such as what compiler to use. So users must maintain a configuration file.

# Collect Packages

Different from other package managers, `packman` must works in poor network connection situations. For example, many servers are isolated from the outer internet, `yum` (in RedHat Linux distribution branch) or `apt-get` (in Debian branch) refuse to provide service. So `packman` can collect the needed packages in a computer which can access internet