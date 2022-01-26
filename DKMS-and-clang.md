Support for building out of tree kernel modules via DKMS with clang and ld.lld was added in the [3.0.2 release](https://github.com/dell/dkms/pull/169).

If you observe the following warnings from DKMS:
```
warning: the compiler differs from the one used to build the kernel
  The kernel was built by: clang version XX.X.X
  You are using:           gcc YY.Y.Y
```
Check that:
1. your DKMS version is at least 3.0.2
2. clang and ld.lld are in (or symlinked from) the specific `$PATH`s DKMS uses, see below.

Note, at least as of the 3.0.2 release, DKMS will ignore the user's `$PATH` and instead rely on [its own](https://github.com/dell/dkms/blob/41efbd50f635af0ec230478525e5be56d6003896/dkms.in#L2163-L2164) list.  That means you may need to add a symlink to you clang binary in one of these directories if clang isn't already installed into one of them. The same hold for the linker, ld.lld as well.  The allowlist for `$PATH`s that DKMS will use is currently `PATH="/bin:/sbin:/usr/bin:/usr/sbin:/usr/lib/dkms"` (but can change since this was written).