# Basic Usages

## Installation

**It is recommended to use GIT way, since all newly features or bugfixs can be accessed immediately. On the other hand, when you use tarball, there will be a latency time before those new things are collected to form a new release.**

### Use GIT

`packman` is version controlled by `git` and resides in GitHub. It is highly recommended to get `packman` by the following command:

```
$ git clone https://github.com/dongli/packman
```

### Use tarball

In some cases, `git` is not available, you can download the release tarball from [here](https://github.com/dongli/packman/releases). After downloading, just untar `packman-*.tar.gz` to a convenient location.


***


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

***Do not just copy the following template, understand it please!!!***

To accommodate the situation that many users use one account in the server, `packman` can not assume a fixed location to install packages and fixed configuration such as what compiler to use. So users must maintain a configuration file for themselves. **If the configuration file is located in `<path of packman>/packman.conifg`, then `<config file>` in the following command invoking can be omitted.** The following is a template:

```
package_root = "/opt/packman/packages" # Where should PACKMAN collect packages to?
install_root = "/opt/packman"          # Where should PACKMAN install packages to?
defaults = {
  "compiler_set" => 1,                 # Default compiler set.
  "mpi" => "openmpi"                   # Default MPI library implementation.
}
compiler_set_0 = {                     # Specify a compiler set by listing the compilers
  "c" => "gcc",                        #   for different languages.
  "c++" => "g++",
  "fortran" => "ifort"
}
compiler_set_1 = {                     # Specify a compiler set that is installed by PACKMAN.
  "installed_by_packman" => "gcc"
}
package_gcc = {                        # Specify a package.
  "compiler_set" => 0
}
package_netcdf_fortran = {             # Specify another package.
  "compiler_set" => [0,1],
  "use_mpi" => "mpich"
}
package_ncl = {
  "use_binary" => true,
  "version" => "6.2.1"
}
```

Most of the items above should explain themselves. The `compiler_set_1` is for declaring that `packman` can use the `gcc` compilers that will be installed. `package_netcdf_fortran` will be compiled by using the first compiler set and the newly installed `gcc` compiler set, the parallel option is also turned on by using `mpich`. `package_ncl` section tells `packman` to install a binary version of ncl and the version is `6.2.1`.

Set the proper defaults in `defaults` section so that `packman` can do the job without asking users.


# Collect Packages

**Note: Now you could use `install` subcommand directly. If the package is not downloaded, `packman` will get it from internet if connection is ok, otherwise `packman` will try to use available FTP mirror.**

Different from other package managers, `packman` must works in poor network connection situations. For example, many servers are isolated from the outer internet, `yum` (in RedHat Linux distribution branch) or `apt-get` (in Debian branch) refuse to provide service. So users can use `packman` to collect the needed packages in a computer which can access internet, and then upload `packman` and the packages to the server for offline installation.

When the needed packages are selected in the configuration file (say `<config file>`, it can be omitted when `<config file>` is `<path of packman>/packman.config`), you can collected them by:

```
$ packman collect <config file>
```

or you can collected all the defined packages:

```
$ packman collect -all <config file>
```

A FTP mirror service is provided by `packman` to skip the uploading of packages, see details in [[here|FTP-Mirror-Service]].

# Install Packages

Install package is an error prone and tedious job, so several great package managers come upon the stage. The one that `packman` imitates is [Homebrew](http://brew.sh), but `packman` does not copycat `homebrew`. The goal of `packman` is to support the installation of packages on most popular Linux distributions (e.g. Fedora, CentOS, RedHat Enterprise and Ubuntu) and also Mac OS X.

After select which packages to install in `<config file>` and what compiler sets to use when compiling each package, you can install those packages by single one command:

```
$ packman install [<config file>]
```

`<config file>` can be omitted when it is `<path of packman>/packman.config` (the default one).

You can also specify which packages to install in the command line:

```
$ packman install [-ask] mpich netcdf_fortran
```

`packman` will read the default `<config file>` and install the specified packages. When `-ask` option is given, `packman` will ask user for option choice.

# Switch Packages

Since you can compile the packages with different packages, `packman` organises the different version as the following example:

```
<install root>/netcdf_c/4.3.2/0
<install root>/netcdf_c/4.3.2/1
```

Within each directory, there is a `bashrc` file as

```
# 6e1bacab02e5220954fe0328d710ebb71c071d19
export NETCDF_C_ROOT=<install root>/netcdf_c/4.3.2/1
export PATH=${NETCDF_C_ROOT}/bin:${PATH}
export MANPATH="${NETCDF_C_ROOT}/share/man:${MANPATH}"
export NETCDF_C_INCLUDE="-I${NETCDF_C_ROOT}/include"
export NETCDF_C_LIBRARY="-L<install root>/netcdf_c/4.3.2/1/lib"
export DYLD_LIBRARY_PATH="<install root>/netcdf_c/4.3.2/1/lib:${DYLD_LIBRARY_PATH}"
export NETCDF_C_RPATH="<install root>/netcdf_c/4.3.2/1/lib"
export PKG_CONFIG_PATH="${NETCDF_C_ROOT}/lib/pkgconfig:${PKG_CONFIG_PATH}"
```

You can set `compiler_set` in `defaults` section of `<config file>` to choose which compiler set is active, and generate a overall `bashrc` file in `<install root>` directory by:

```
packman switch <config file>
```

At last, you need to source that `bashrc` manually or in your `~/.bashrc`.

# Remove packages

The packages installed by `packman` are separated in the individual directories, so removing a package should be easy as just removing the corresponding directory. This may break the dependencies among packages. We am working on to better handle the dependency checking.