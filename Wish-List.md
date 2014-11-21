# Wish List of PACKMAN

## Great! They are done!
- [x] Provide binary installation when upstream has, such as `ncl` which is very difficult to build;
- [x] Manage multiple version of a package so that users can choose what they want;
- [x] Add `remove` subcommand to uninstall packages;
- [x] Support MPI building of packages;
- [x] Handle conflict packages such as `mpich` and `openmpi`;
- [x] Support the update without the use of `git`;
- [x] Support PGI compilers;

## Short term
- [ ] Add system check for basic build tool readiness;
- [ ] Make packages (e.g. `Netcdf_fortran`) built by different `mpi` coexist;
- [ ] Fix the option propagation and recording in a package collection (different child packages have different options), such as `hyrax` and `wrf`;
- [ ] Automatically set the proper build job number, e.g. `make -j2`;
- [ ] Support multiple compiler sets with the same vendor, e.g. different versions of Intel compilers;

## Mid term
- [ ] Add `upgrade` subcommand;
- [ ] Provide `-purge` option to uninstall the unneeded dependency packages;
- [ ] Provide a subcommand to `rsync` downloaded packages and packman to the servers without using the great FTP mirror service (Many users do not have enough computer operation skill);

## Long term
- [ ] Make the installed packages be able to reallocate; (**I really miss this! Anyone can help?**)