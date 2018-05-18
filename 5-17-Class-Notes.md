Topics discussed today:
- Creating a log server
- Packaging finished scripts as RPMs

Database and NFS servers should have off-site redundancy (backups).

Referencing https://github.com/nic-instruction/hello-nti-320/wiki/Backups for backup material. 
Looked over the Postgres link first -> 24.1 SQL dump (https://www.postgresql.org/docs/9.1/static/backup-dump.html). This method isn't recommended for large databases, as it isn't incremental (and would take forever/tie up resources). If backing up a large database, pipe to gzip to compress the file.

- Went over the email command, can be piped to should off-machine monitoring need to be done on a cronned process: 

- Filesystem backup: all Postgres data lives in /var/lib/pgsql/data, **not** /usr/local/pgsql/data. 
Postgres must be shut down prior to the filesystem backup method, and can be done by simply making a tarball of that data file. Moving this tarball elsewhere is highly recommended. Snapshots can also be made.

- Continuous Archiving and Point-in-Time Recovery (PITR):
Creates and maintains a write ahead log that can be turned back to bring the database to a former state. A consistent flow, like turning back time. Recommended for large databases with redundancy alongside dumps for known good backups due to heightened risk of backup corruption.

- Standalone hot backups, backups that can be restored quickly should the database be faulty, were discussed and how to create them.

From here, we referred back to Nicole's wiki page on backups and adding our own (first link). Afterward, we went to the rdiff link.

When on the job and there's no security staff present to do audits on your machines, look into reading into a security expert (example: https://www.schneier.com). Nicole also recommends Ars Technica as well as the CentOS security mailing lists, alongside https://thehackernews.com.

We next followed Nicole's guide to create a syslog server at: https://github.com/nic-instruction/hello-nti-320/wiki/Create-a-Network-Log-Server.

When vimming, uncomment lines 15, 16, 19, and 20 (use ":set number" if counting issues arise).
*Finished with Log server build*

- When working towards the final (and the post-install scripts (SNMP for Cacti, logsrv, NRPE, repository), we will deploy them as an RPM. Those installs will go into the "post-install" section of the SPEC. (REMINDER: SPEC files are like blueprints, SOURCES are like raw materials.) We built this in class.


