There are two ways to  build Filebench:

1. From a release tarball
2. From the cloned git repository

## Building Filebench from a release tarball

Download the latest release tarball from the release [page](https://github.com/filebench/filebench/releases), unpack it, and then run traditional `configure`, `make`, and `sudo make install` commands.

## Building Filebench from the Git repository

1. Clone Filebench git repository:
> git clone https://github.com/filebench/filebench.git

2. Generate autotools scripts. Make sure `libtoolize` and `automake` tools are installed and then run the following commands:
> $ libtoolize
>
> $ aclocal
>
> $ autoheader
>
> $ automake --add-missing
>
> $ autoconf

3. Make sure `bison` and `lex` are available in your system. Then,  run traditional `configure`, `make`, and `sudo make install` commands.