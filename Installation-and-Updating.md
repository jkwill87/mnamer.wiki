The latest stable version of mnamer can be installed from PyPI, the Python Package Index.

# Option 1 -- Installing in the Home Directory

The recommended option for most users. Its the easiest and won't interfere with packages installed by system Python.
- Install by running `pip3 install --user mnamer`.
- Update by running `pip3 install --user --upgrade mnamer`.
- Uninstall by running `pip3 uninstall mnamer`.


# Option 2 -- Installing Globally using System Python

This option will make Python available for all user accounts. Generally only recommended under Windows. Installed packages may interfere with system managed packages under MacOS and Linux so use with caution. `sudo` may be required to run these commands.

- Install by running `pip3 install mnamer`.
- Update by running `pip3 install --upgrade mnamer`.
- Uninstall by running `pip3 uninstall mnmaer`.


# Option 3 -- Using pipx

[pipx](https://github.com/pipxproject/pipx) is like a package manager for Python executables. It will install packages under a virtual environment, completely isolating the package and its requirements.

- Install by running `pipx install mnamer.
- Update by running `pipx upgrade mnamer`.
- Uninstall mnamer by running `pipx uninstall mnamer`.
