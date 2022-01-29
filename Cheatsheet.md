Note: all of these should be done in the /usr/src/t2-trunk directory.

## Basic package management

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

**Add custom option/package version to config**
Note: the custom desc file is merged with other ones like the original package desc file
```
# mkdir -p config/<config>/package/<package>
# vi config/<config>/package/<package>/package.desc
```