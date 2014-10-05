# rpath usage

Shared library (see [here](http://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html)) can help to reduce the size of other libraries that depend on it, so it is desired to build libraries into shared mode. The key question when building and using shared libraries is to know where to find them, i.e. let linker `ld` can find them. There are several default locations where `ld` will look up, such as `/usr/lib` and `/usr/local/lib` where system libraries reside. `packman` will install library packages separately in user customized location to better serve easy management purpose. This brings a problem for shared libraries.

When building packages, `packman` is able to find the needed shared libraries (system builtin or just installed), but when users link their programs with the shared libraries, how to ensure all the libraries are exact the one needed? Set `[DY]LD_LIBRARY_PATH` is one solution, but there are still chances that things are messed up. Another solution is to use `-rpath` linker option, which will encode the location of shared libraries into the files (executable or another library), so that `ld` will know where to find the needed shared libraries, no matter what `[DY]LD_LIBRARY_PATH` is set. The following is an example of `libhdf5_fortran.so`:

```
$ readelf -d libhdf5_fortran.so | grep '(NEEDED)\|(RPATH)'
 0x0000000000000001 (NEEDED)  Shared library: [libhdf5.so.8]
 0x0000000000000001 (NEEDED)  Shared library: [libsz.so.2]
 0x0000000000000001 (NEEDED)  Shared library: [libz.so.1]
 0x0000000000000001 (NEEDED)  Shared library: [librt.so.1]
 0x0000000000000001 (NEEDED)  Shared library: [libdl.so.2]
 0x0000000000000001 (NEEDED)  Shared library: [libgfortran.so.3]
 0x0000000000000001 (NEEDED)  Shared library: [libm.so.6]
 0x0000000000000001 (NEEDED)  Shared library: [libquadmath.so.0]
 0x0000000000000001 (NEEDED)  Shared library: [libc.so.6]
 0x0000000000000001 (NEEDED)  Shared library: [libgcc_s.so.1]
 0x000000000000000f (RPATH)   Library rpath:
 [/data/home/reproduce/dongli/tools/hdf5/1.8.13/2/lib:
  /data/home/reproduce/dongli/tools/szip/2.1/2/lib:
  /data/home/reproduce/dongli/tools/gcc/4.9.1/lib/../lib64:
  /data/home/reproduce/dongli/tools/gcc/4.9.1/lib:
  /data/home/reproduce/dongli/tools/gcc/4.9.1/lib64:
  /data/home/reproduce/dongli/tools/zlib/1.2.8/2/lib:
  /data/home/reproduce/dongli/tools/curl/7.37.1/2/lib]
$ ldd libhdf5_fortran.so
  linux-vdso.so.1 =>  (0x00007fff4bbff000)
  libhdf5.so.8 => /data/home/reproduce/dongli/tools/hdf5/1.8.13/2/lib/libhdf5.so.8 (0x00002b8f98aeb000)
  libsz.so.2 => /data/home/reproduce/dongli/tools/szip/2.1/2/lib/libsz.so.2 (0x00002b8f98fd1000)
  libz.so.1 => /data/home/reproduce/dongli/tools/zlib/1.2.8/2/lib/libz.so.1 (0x00002b8f991e4000)
  librt.so.1 => /lib64/librt.so.1 (0x00002b8f99413000)
  libdl.so.2 => /lib64/libdl.so.2 (0x00002b8f9961b000)
  libgfortran.so.3 => /data/home/reproduce/dongli/tools/gcc/4.9.1/lib/../lib64/libgfortran.so.3 (0x00002b8f9981f000)
  libm.so.6 => /lib64/libm.so.6 (0x00002b8f99b3c000)
  libquadmath.so.0 => /data/home/reproduce/dongli/tools/gcc/4.9.1/lib/../lib64/libquadmath.so.0 (0x00002b8f99dc0000)
  libc.so.6 => /lib64/libc.so.6 (0x00002b8f99ffd000)
  libgcc_s.so.1 => /data/home/reproduce/dongli/tools/gcc/4.9.1/lib/../lib64/libgcc_s.so.1 (0x00002b8f9a392000)
  libpthread.so.0 => /lib64/libpthread.so.0 (0x00002b8f9a5a8000)
  /lib64/ld-linux-x86-64.so.2 (0x00000035cdc00000)
```

as you can see, `libhdf5.so.8`, `libsz.so.2`, `libz.so.1`, etc. are all the needed ones as expected.

# Create and apply patch

# Build shared libraries in Cygwin

* http://sourceware.org/autobook/autobook/autobook_88.html
* https://sourceware.org/autobook/autobook/autobook_172.html#SEC172

```
`-no-undefined'
Modern architectures allow us to create shared libraries with undefined symbols, provided those symbols are resolved 
(usually by the executable which loads the library) at runtime. Unfortunately, there are some architectures (notably
AIX and Windows) which require that all symbols are resolved when the library is linked. If you know that your
library has no unresolved symbols at link time, then adding this option tells libtool that it will be able to build 
a shared library, even on architectures which have this requirement.
```

```
Historically, the default behaviour of Libtool was as if `-no-undefined' was always passed on the command line, but it proved to be annoying to developers who had to constantly turn it off so that their ELF libraries could be featureful. Now it has to be defined explicitly if you need it.
There are is a tradeoff:

If you don't specify `-no-undefined', then Libtool will not build shared libraries on platforms which don't allow 
undefined symbols at link time for such a library.
It is only safe to specify this flag when you know for certain that all of the libraries symbols are defined at link 
time, otherwise the `-no-undefined' link will appear to work until it is tried on a platform which requires all 
symbols to be defined. Libtool will try to link the shared library in this case (because you told it that you have 
not left any undefined symbols), but the link will fail, because there are undefined symbols in spite of what you 
told Libtool.
```

# CMake pitfalls

## Boost pitfalls

Set `Boost_NO_BOOST_CMAKE` to `ON` to let `cmake` do the dirty jobs of finding which `boost` libraries to link. If `boost` is installed in a customized location as `packman` does, set `BOOST_ROOT`.

# Mac dynamic library pitfalls

* http://qin.laya.com/tech_coding_help/dylib_linking.html