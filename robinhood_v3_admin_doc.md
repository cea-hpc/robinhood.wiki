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
#### Prerequisites
#### Installation from RPMs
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