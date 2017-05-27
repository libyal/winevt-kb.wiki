winevt-kb is a project to build a Windows Event Log knowledge base.

winevtrc is a Python module part of winevt-kb to allow reuse of Windows Event Log resources.

**Note that this a continuous work in progress**

### Project status

[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | ---
[![build status](https://travis-ci.org/libyal/winevt-kb.svg?branch=master)](https://travis-ci.org/libyal/winevt-kb) | [![Build status](https://ci.appveyor.com/api/projects/status/wefxn5t199aqc57s?svg=true)](https://ci.appveyor.com/project/joachimmetz/winevt-kb) | [![Coverage Status](https://coveralls.io/repos/libyal/winevt-kb/badge.svg?branch=master)](https://coveralls.io/r/libyal/winevt-kb?branch=master) | [![PyPI version](https://badge.fury.io/py/winevtrc.svg)](https://badge.fury.io/py/winevtrc)

### Dependencies
* [dfVFS](https://github.com/log2timeline/dfvfs/); Digital Forensics Virtual File System
* [pyregf](https://github.com/libyal/libregf/); Python-bindings to access the Windows NT Registry File (REGF) format
* [pyexe](https://github.com/libyal/libexe/); Python-bindings to access the executable (EXE) format
* [pywrc](https://github.com/libyal/libwrc/); Python-bindings to access the Windows Resource Compiler (WRC) format

### Also see

* [libevt](https://github.com/libyal/libevt/); library and tooling to access the Windows Event Log (EVT) format.
* [libevtx](https://github.com/libyal/libevtx/); library and tooling to access the Windows XML Event Log (EVTX) format.
