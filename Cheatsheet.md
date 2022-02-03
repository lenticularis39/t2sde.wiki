Note: all of these should be done in the /usr/src/t2-trunk directory.

## Basic package management

**Editing/generating default config**
```
# scripts/Config
```

**Installing a new package (dependency auto-resolution)**
```
# scripts/Emerge-Pkg <package>
```

**Installing a new package (without dependencies)**
```
# scripts/Emerge-Pkg -deps=none <package>
```

**Looking up package by name**
```
# scripts/Find-Pkg <string>
```

**Updating all packages in the system (excl. linux and glibc)**
```
# scripts/Emerge-Pkg -system
```

**Updating linux/glibc**
```
# scripts/Emerge-Pkg -force linux
# scripts/Emerge-Pkg -force glibc
```

**Removing a package (installed or failed build)**
```
# mine -r <package>
```

## Advanced package management

**Installing another version of package into /opt**
```
# VER=`mine -q <package> | cut -d ' ' -f 2`
# scripts/Update-Pkg <package> <version>
# scripts/Build-Pkg -prefix /opt/<package>-<version> <package>=<package>-<version>
# scripts/Update-Pkg <package> $VER
```

**Preventing rebuild of package with build errors**
```
# sed -i 's/ ERROR$//' /var/adm/cache/<package>
```

**Trigger rebuild of package when building a target**
```
# rm build/.../var/adm/logs/<phase>-<package>.log
```

## Sideloading T2 packages on another Linux distribution

You need to have these packages installed: zstd, curl, bash with plugin support, gawk, subversion (to download T2 source). Then proceed configuring with `scripts/Config`, adding `-I/opt/t2/include` and `-L/opt/t2/lib` (and/or `-L/opt/t2/lib64`) to additional GCC flags. You also have to add `/opt/t2/lib` and/or `/opt/t2/lib64` into `/etc/ld.so.conf` or create a separate `/etc/ld.so.conf.d/t2.conf` file for it and run `ldconfig` as root.

Then you can build packages like this (you'll have to manage dependencies yourself):

```
scripts/Download <package>
scripts/Build-Pkg -prefix /opt/t2 <package>
```

Known problems:
- Some packages install things in root directly without the prefix, this might interfere with your distro's packages

If you're not afraid of adjusting stuff, you can also try this on other Unix systems (Solaris, HP-UX, macOS, ...). For macOS also see René Rebe's YouTube channel.