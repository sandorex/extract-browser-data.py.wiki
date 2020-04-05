## Lockfile
Firefox lockfile is kinda weird

### Windows
On windows there is `parent.lock` which is open by the Firefox process while it's running and cannot be deleted, also serves some purpose when testing for crashes, so it's not recommended to delete it without restoring it with same exact `atime`, `mtime`, etc

### Unix
On unix there is `.lock` which points to `0.0.0.0:+1234` where `0.0.0.0` is some kind of address and `+1234` is the PID of the Firefox process

# Databases
Firefox uses `sqlite3` databases with `PRAGMA user_version`, so it's pretty easy to get the version of the database

> **NOTICE** Only databases that are currently being used or were used are written here
> **TODO** Add diagrams for the databases

## Places
Places (`places.sqlite`) contains:
- Browsing history
- Download history
- Bookmarks
- Maybe something else but that probably isn't very important

## Cookies
Cookies (`cookies.sqlite`) contains cookies duh

# Other Important Files

## Containers
Containers (`container.json`) contains Firefox containers, it's available even without enabling the containers in settings

## Extensions and Addons
Extensions (`extensions.json`) contains extensions while Addons (`addons.json`) contains extensions and addons like flash player for example

Extensions is used code cause i had issues when Addons were outdated by some kind of voodoo

## Sessionstore
Sessionstore (`sessionstore.jsonlz4` or `sessionstore-backups/previous.jsonlz4`) is a json file in mozzila's lz4 format which is explained [below](#LZ4)

# LZ4
Mozzila's own format which is basically lz4 with their own header `mozLz40\0`