# coding-python-kids

Python programming of kids.

`turtle` is a standard lib of Python and will be packaged with Python distribution, but not in `brew` installed version on macOS.

You can install a new version using `pyenv`. See <https://lasy.readthedocs.io/devel/python/pyenv.html>.

Before installation, `tcl-tk` must be installed:

```console
$ brew install tcl-tk
```

Then you should build the new Python against the installed `tcl-tk` lib:

```sh
export LDFLAGS="-L$(brew --prefix tcl-tk)/lib"
export CPPFLAGS="-I$(brew --prefix tcl-tk)/include"
export PKG_CONFIG_PATH="$(brew --prefix tcl-tk)/lib/pkgconfig"
```

MIT License: <https://lasy.fwh.is/mit_license>.
