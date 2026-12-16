# PyAppify Python

This library lets a Python application check for updates and control its own update UI.
It supports the [PyAppify launcher](https://github.com/ok-oldking/pyappify), portable ZIPs
and HTTP installers built with [pyappify-action](https://github.com/ok-oldking/pyappify-action).

Install `pyappify` for package updates. Use `pyappify[standalone]` if your application also
updates a Git checkout directly. The Windows packaging action can produce both installer
variants from the same project.

Call `pyappify.is_package_install()` to detect a ZIP or HTTP installation.
`pyappify.get_update_sources()` reports the available package sources and current selection.
Applications upgrading older CMD-only packages can call `pyappify.install_portable_launcher()`
to install the verified launcher included in the new package.
