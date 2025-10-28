Below are the steps required to install the optional `PyICU` library which is required for correct language aware alphabetical card dividers sorting. Find the detailed instructions as [PyICU homepage](https://gitlab.pyicu.org/main/pyicu).

### Ubuntu
```
sudo apt-get update
sudo apt-get install python3-icu
```

### Windows
Download latest pyICU wheel file from https://github.com/cgohlke/pyicu-build/releases:
- `cp312` for Python 3.12, `cp39` for Python 3.9, etc.
- win_amd64 for Windows 64-bit

Install the wheel on the command line, for example for Python 3.12 64-bit
`py.exe -3.12 -m pip install PyICU-2.12-cp312-cp312-win_amd64.whl`

### macOS
```
# instal Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# add Homebrew to PATH
(echo; echo 'eval "$(/usr/local/bin/brew shellenv)"') >> ~/.zprofile
eval "$(/usr/local/bin/brew shellenv)"

# install libicu (keg-only)
brew install pkg-config icu4c

# let setup.py discover keg-only icu4c via pkg-config, intel macs:
export PATH="/usr/local/opt/icu4c/bin:/usr/local/opt/icu4c/sbin:$PATH"
export PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/usr/local/opt/icu4c/lib/pkgconfig"
# or for apple silicon macs:
export PATH="/opt/homebrew/opt/icu4c/bin:/usr/local/opt/icu4c/sbin:$PATH"
export PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/opt/homebrew/opt/icu4c/lib/pkgconfig"

# EITHER - when using a gcc-built CPython (e.g. from Homebrew)
export CC="$(which gcc)" CXX="$(which g++)"
# OR - when using system CPython or another clang-based CPython, ensure system clang is used (for proper libstdc++ https://gitlab.pyicu.org/main/pyicu/issues/5#issuecomment-291631507):
unset CC CXX

# avoid wheels from previous runs or PyPI
pip install --no-binary=:pyicu: pyicu
```