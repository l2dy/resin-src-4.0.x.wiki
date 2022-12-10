Welcome to the resin-src wiki!

## Import process

1. `git init resin-src && cd resin-src`
2. Download all resin-4.0.x-src.tar.gz files from https://caucho.com/products/resin/download/gpl.
3. `/usr/share/git/contrib/fast-import/import-tars.perl resin-4.0.{0..66}-src.tar.gz`
4. `git filter-branch -d <tmpfs mount, e.g. /dev/shm>/.git-rewrite --index-filter 'git rm -r --cached --ignore-unmatch lib/*.jar ext-lib project-jars webapp-jars win32 win64 *.exe compat/javaee-15.jar aclocal.m4 automake configure'`
5. Recover folder structure and missing parts.

## Build instructions

### Prerequisites

1. JDK 8, set as `JAVA_HOME`.
2. Apache Ant.
3. Autoconf, Automake and Libtool from GNU.

### Pack

```sh
ant -Dversion=4.0.XX dist
```

## Eclipse plugin build instructions

```sh
ant -Dversion=4.0.XX -Declipse.home=/... eclipse2
```

## NetBeans plugin build instructions

1. Open `artifacts/netbeans` as a project in Apache Netbeans IDE 16.
2. Right click on the project and click "Create NBM".
3. Install the NBM in `artifacts/netbeans/build`.