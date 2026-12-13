# MySQL Workbench in snap

[![Available on Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/mysql-workbench-community)

A wrapper for the official deb package `mysql-workbench` (26.x) from [mysql](https://dev.mysql.com/downloads/workbench/).

Since 26.x, MySQL Workbench is a new application: an Electron app built on top of MySQL Shell (bundled, with its own
Python and OpenSSL). It replaces the GTK/C++ Workbench 8.0 (`mysql-workbench-community`).

Official packages from mysql tend to take a long time to come out on newly released operating systems or they don't
even exist. Wrapping this package in snap makes it possible to use a new or different distribution regardless of the
releases from mysql team.

### Connections
If you use connections, Workbench use Password Manager and ssh to work properly.

So it is necessary to give this permission explicitly.
```shell
snap connect mysql-workbench-community:password-manager-service 
snap connect mysql-workbench-community:ssh-keys
```
Or if you use files on external disks or need to print files, too.
```shell
snap connect mysql-workbench-community:cups-control
snap connect mysql-workbench-community:removable-media
```

### Notes
- Application data lives in `~/snap/mysql-workbench-community/current/.config/MySQL Workbench/`.
- Upgrading from the 8.0 snap: the classic connections (`~/.mysql/workbench/connections.xml` inside the snap home)
  are kept by snapd and Workbench 26.x offers to import them. `snap revert` goes back to 8.0 with its data intact.
