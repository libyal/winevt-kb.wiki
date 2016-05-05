winevt-kb is a project dedicated to various Windows Event Log resources initially intended for forensics analysis.

**Note that this a continuous work in progress**

Dependencies:
* [dfVFS](https://github.com/log2timeline/dfvfs/); Digital Forensics Virtual File System
* [pyregf](https://github.com/libyal/libregf/); Python-bindings to access the Windows NT Registry File (REGF) format
* [pyexe](https://github.com/libyal/libexe/); Python-bindings to access the executable (EXE) format
* [pywrc](https://github.com/libyal/libwrc/); Python-bindings to access the Windows Resource Compiler (WRC) format

Also see:
* [libevt](https://github.com/libyal/libevt/); library and tooling to access the Windows Event Log (EVT) format.
* [libevtx](https://github.com/libyal/libevtx/); library and tooling to access the Windows XML Event Log (EVTX) format.


### Project status

[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/)
--- | --- | --- 
[![build status](https://travis-ci.org/log2timeline/winevt-kb.svg?branch=master)](https://travis-ci.org/log2timeline/winevt-kb) | [![Build status](https://ci.appveyor.com/api/projects/status/wefxn5t199aqc57s?svg=true)](https://ci.appveyor.com/project/joachimmetz/winevt-kb) | [![Coverage Status](https://coveralls.io/repos/log2timeline/winevt-kb/badge.svg?branch=master)](https://coveralls.io/r/log2timeline/winevt-kb?branch=master)