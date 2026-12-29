# muse_api
Clone of the muse_api repository at https://gitlab.com/221e-Repositories/muse/python/muse_api for use by Reforge Robotics


# Muse API

## Prerequisites
- Python >= 3.9.13
- requirements.txt: bleak (any version), frozendict (v2.3.4)

The installed `muse-api` package only needs frozendict: `Muse_Data`, `Muse_HW` and
`Muse_Utils` build and decode Muse command bytes and never import bleak. bleak is
listed in requirements.txt only for the `ble_conn.py` example, which talks to the
device over Bluetooth Low Energy. Applications choose their own BLE library and version.
	To install requirements needed, run from a terminal the following command
	```
	pip install -r requirements.txt
	```

You can verify the version of the two packages running the following commands:
```
pip show bleak
pip show frozendict
```

## Development environment
- Visual Studio Code
- Anaconda: conda 23.1.0

## Operating Systems tested
- Ubuntu 20.04
- Ubuntu 22.04
- Fedora 40
- Windows 10
- Windows 11

## Issues
All contributions, bug reports, bug fixes, documentation improvements, enhancements and ideas are welcome. These should be submitted at [info@221e.com](mailto:info@221e.com), including the following information:
- Issue/problem description
- Operating System and version (e.g.: Windows 10, Ubuntu 22.04)
- Python version
- bleak package version
- IDE used (e.g.: Visual Studio Code)