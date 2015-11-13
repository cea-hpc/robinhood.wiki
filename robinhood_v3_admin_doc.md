# Robinhood v3 admin documentation (work in progress)

## Installation
### Hardware considerations
Robinhood relies on a database backend to store a filesystem metadata replicate.
Currently, it can use MySQL as database, or MariaDB (community version of MySQL).
MySQL/MariaDB offer a choice of DB engines like InnoDB, MyISAM, TokuDB, ...

Running the database mainly determine the hardware requirements for a robinhood installation
in terms of disk, memory and CPU:
* It is recommended to store the database on a dedicated disk, different from the system.
You can mount this disk as the default MySQL data path `/var/lib/mysql` or specify an alternative path in `/etc/my.cnf` (`datadir` parameter).
* Required disk space is around 1KB per entry (e.g. 100GB for 100 million entries, 1TB for 1 billion entries...). This sizing is influenced by filesystems contents profile like entry name and path length, stripe width...
* A writeback cache protected from power loss greatly improves robinhood ingest rate without compromising database consistency.
* SSDs are better for databases than classic spinning disks. Even if using a writeback cache, SSD will speed up random reads on the database, which are involved for reporting and policy scheduling, and if the memory cannot hold the whole DB. SSDs also offer much more IOPS if you don't have a write-back cache.
* The more memory, the better. Of course, the ideal configuration is to have all the DB cached in memory, which is currently possible with a few hundreds millions of entries. Else the DB engine has to read from disk in some cases, which results in lower performance. Don't forget to tune database memory pool size whose default is ridiculously low, else all your gigabytes of memory will be useless.
* Benchmarks show it is better to have a higher CPU frequency vs. more CPU cores. E.g. prefer 3GHz 8 cores than 2.5GHz 12 cores.

### Software installation
#### Components and location
Robinhood requires:
* Access to the filesystem to manage: it must run on a filesystem client.
* Access to a MySQL or MariaDB database.
 * It is recommended to run Robinhood on the same machine as the database server to avoid network latency for accessing the database.
 * If it is not possible, the Robinhood machine must at least be configured as a database client.

#### Software prerequisites
The following software is required on robinhood machine:
* MySQL or MariaDB client >= 5.1.6
* glib2 >= 2.16
* mailx (for sending mail alerts)
* Robinhood supports all POSIX filesystems, and provides exclusive features for all Lustre versions since 1.8.

* Specific requirements for Lustre/HSM feature (robinhood "lhsm" status manager):
  * Lustre >= 2.5 (both client and servers)

* Specific requirements for backup feature (robinhood "backup" status manager):
  * Lustre >= 2.0 (both client and servers)

#### Installation from RPMs

Pre-generated RPMs are available on sourceforge download center, for the following configurations:
* x86_64 architectures, RHEL 5/6/7 families.
* Built with the default MySQL or MariaDB version for the given RHEL release.
* Filesystems: POSIX, Lustre 1.8, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7

`robinhood-adm` package provides:
* Administration helpers for database and filesystem management (`rbh-config` command). It is to be installed on robinhood host. It can also be helpful on Lustre MDS with Lustre 2.x.

`robinhood-3.X-X-posix` package provides:
* Robinhood for POSIX filesystems (include binaries, `/etc/init.d/robinhood` service, man pages, configuration templates, policy-specific plugins...).

`robinhood-3.X-X-lustreX.X` package provides:
* Robinhood with exclusive features for Lustre filesystems (include binaries, `/etc/init.d/robinhood` service, man pages, configuration templates, policy-specific plugins...).

Note that `robinhood-*-posix` and `robinhood-*-lustre` packages are not compatible. They can't be installed together on the same system, except in an alternative path (see _Installation from sources_ below for details about building robinhood to run in non-standard paths).

#### Installation from sources
### Database setup and tunings
### Lustre setup and tunings

## Feeding the beast
### Initial scan
### Regular scan
### Reading Lustre changelogs
### Optimizing ingest rate

## Policies
### From v2 to v3
### Policy concepts
#### Actions
#### Action parameters
### Policy declarations
#### Templates and legacy policies
#### Policy declaration
### Policy parameters
### Policy rules

## Plugins documentation
### common
### lhsm
### backup