Hellbender-OS repository contains modified files from [binutils-2.25.tar.gz](http://ftp.gnu.org/gnu/binutils/binutils-2.25.tar.gz) and [gcc-4.9.2.tar.gz](ftp://ftp.fu-berlin.de/unix/languages/gcc/releases/gcc-4.9.2/gcc-4.9.2.tar.gz).

To compile the tool chain:
* extract the TAR packages into their respective directories under the repository root.
* run "git checkout ." to replace repository files overwritten by the packages.
* run the "./headers.sh" script in the repository root to populate "sysroot/".
* compile the target "i686-hellbender" with "sysroot/", using [tool chain build instructions](http://wiki.osdev.org/Hosted_GCC_Cross-Compiler) found in the OSDev Wiki.
