# Computer Software DB for MiSTer — PDP-1

Collection of PDP-1 software for MiSTer.

**Review collection.** Held back from the initial Update All selection.

[CSDB on Internet Archive](https://archive.org/details/mister-csdb) hosts the software. The CSV lists each file, installation path, size and MD5 checksum.

### Installation

Add this section to `downloader.ini` on the MiSTer SD card and run MiSTer Downloader or Update All. If switching from OSGDB, replace its section for this system. The new software folder starts with `CSDB - `. Existing OSGDB folders may remain on disk.

```ini
[ajgowans/csdb-pdp1]
db_url = https://raw.githubusercontent.com/ajgowans/csdb-pdp1/db/db.json.zip
```
