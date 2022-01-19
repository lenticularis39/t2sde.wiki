Note: all of these should be done in the /usr/src/t2-trunk directory.

**Installing a new package (dependency auto-resolution)**
```
# scripts/Emerge-Pkg <package>
```

**Installing a new package (without dependencies)**
```
# scripts/Emerge-Pkg -deps=none <package>
```

**Installing another version of package into /opt**
```
# VER=`mine -q <package> | cut -d ' ' -f 2`
# scripts/Update-Pkg <package> <version>
# scripts/Build-Pkg -prefix /opt/<package>-<version> <package>=<package>-<version>
# scripts/Update-Pkg <package> $VER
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