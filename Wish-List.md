# Wish List of PACKMAN

## Great! They are done!
* [**DONE**] Provide binary installation when upstream has, such as `ncl` which is very difficult to build;
* [**DONE**] Manage multiple version of a package so that users can choose what they want;
* [**DONE**] Add `remove` subcommand to uninstall packages;
* [**DONE**] Support MPI building of packages;
* [**DONE**] Handle conflict packages such as `mpich` and `openmpi`;
* [**DONE**] Support the update without the use of `git`;

## Short term
* Make packages (e.g. `Netcdf_fortran`) built by different `mpi` coexist;

## Mid term
* Support PGI compilers;
* Add `upgrade` subcommand;
* Provide `-purge` option to uninstall the unneeded dependency packages;

## Long term
* Make the installed packages be able to reallocate; (**I really miss this! Anyone can help?**)