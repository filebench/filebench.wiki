This page lists the steps necessary to publish Filebench releases.

1. Tag version should be of the form **X.Y.Z** or **X.Y-alphaZ**

2. Release title must not contain spaces. Otherwise, Sourceforge (which pulls releases automatically from github) creates ugly file names with spaces. Specifically, release titles of **filebench-X.Y.Z** or **filebench-X.Y-alphaZ** form seems to be a good convention.

3. Release description must be *non-empty*. Otherwise Sourceforge does not create necessary README.md files in its "Files" section. Description is convenient to organize as a bullet list. *Notice:* sometimes, even though release description is in place, README.md is not exported to Sourceforge. We ignore this small glitch.

4. After a release is done on Github it will automatically appear on Sourceforge. Note: it might take several minutes for Sourceforge to pull the new release.

To include autotool scripts in the release, you need to manually generate the release archives and upload them to Github during the release drafting process. The following script can generate the `.tar.gz` and `.zip` archives for you:
```bash
  1 #!/bin/bash
  2 # Run from within git repo to generate the release archives
  3 
  4 version="`grep AC_INIT configure.ac | grep -Po '\[\K[^\]]*' | tail -1`"
  5 
  6 
  7 # Step 1: Generate auto-tool scripts
  8 libtoolize || exit 1
  9 aclocal || exit 1
 10 autoheader || exit 1
 11 automake -a || exit 1
 12 autoconf || exit 1
 13 
 14 # Step 2: Copy into a properly named directory
 15 cd ..
 16 cp --dereference -Rvf filebench filebench-$version
 17 
 18 # Step 3: Remove git repo metadata
 19 cd filebench-$version
 20 rm -Rvf .git .gitignore
 21 cd ..
 22 
 23 # Step 4: Generate tarballs
 24 tar -czvf filebench-$version.tar.gz filebench-$version
 25 zip -r filebench-$version.zip filebench-$version
```