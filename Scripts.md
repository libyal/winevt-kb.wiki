# extract.py
The script extract.py extracts the Windows Event Log message resources from the various resource files. It will:
* determine the Windows Event Log provides from the Registry
* read the messages tables from the PE/COFF resource files

By default extract.py will output the extracted data to stdout. To store the Windows Event Log message resources in SQLite databases run:
```
python extract.py --db ./winevt-db/ ~/Images/win2k3.img
```

The SQLite databases are intended as an intermediate storage that can be used to analyze Windows Event Log message resources of different versions of Windows and the export.py script should be used to create a portable version of the data.

## Intermediate storage
The extract.py script will create multiple types of SQLite database files, namely:
* winevt-db/winevt-kb.db; the main database that contains information about the Event Log providers and message (resource) files;
* winevt-db/*.db; the message resource databases that contain the Windows Event Log message resources extracted from the resource files.

# export.py
**TODO**