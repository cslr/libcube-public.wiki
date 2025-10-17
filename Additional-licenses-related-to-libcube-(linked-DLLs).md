LibCube library links with following libraries:

* G++ libraries (libgcc_s_seh-1.dll, libgfortran-5.dll, libgomp-10.dll, libquadmath-0.dll, libstd++-6.dll): these are mostly GPL with linking/runtime exception so you can have closed source library/code when linking with C/C++ libraries.
* GMP library (libgmp-10.dll): uses LGPL license which means linking to library don't make it (L)GPL so source can be closed.
* OpenBLAS (libopenblas.dll): BSD-license, so you can use it rather freely without problems.
* Libwinpthread-1.dll: [MIT](https://spdx.org/licenses/MIT.html) AND [BSD-3-Clause-Clear](https://spdx.org/licenses/BSD-3-Clause-Clear.html), so can be used freely.

The libCube binaries (DLL and support and header files) are licensed with MIT license.