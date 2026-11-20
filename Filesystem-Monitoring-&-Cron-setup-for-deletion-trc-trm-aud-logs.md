In Oracle DBA administration, filesystem monitoring is important because trace files, trace metadata files and audit files continuously consume disk space.

We will configure two things in the Oracle Linux 7.9 / Oracle Database 19c lab:

1. Filesystem monitoring: Monitor disk utilization and identify filesystems approaching 80% or 90%.

2. Automatic cleanup using Cron: Schedule cleanup of old .trc, .trm and .aud files.

**To monitor file system**

<img width="721" height="183" alt="file system monitoring 1" src="https://github.com/user-attachments/assets/98684098-3b3a-4da5-8897-329916dbf669" />

When a customer does not able to perform transactions, actions of a DBA:

- ps -ef | grep pmon (DB status)

- ps -ef | grep tns (connectivity)

- tail -1000f /u01/app/oracle/diag/rdbms/PROD/PROD/trace/alert_prod.log (Alert log)

If there is a error found regarding archive log like (archiver continuing / archiver failing), these errors show when archive log is filling up.

To fix the error,

_**Delete archivelog until time 'sysdate -1'**_ (where 1 = the no. of days before now) as per the retaintion policy.

<img width="1582" height="456" alt="image" src="https://github.com/user-attachments/assets/cdad1451-3ef0-4144-ac3d-0bbc91bb0348" />

In case DBA is not allowed to delete archivelog, the size of db_recovery_file_dest needs to be increased.

<img width="735" height="206" alt="FRA utilization 4" src="https://github.com/user-attachments/assets/adfa535a-0877-4cd7-b232-34b0e543739b" />

When the used% is crossed 80%, i.e. for example, /u01 is 82% full, to reduce the used%,

<img width="788" height="465" alt="file system monitoring 2" src="https://github.com/user-attachments/assets/e6b7d253-cc92-43dc-94b0-7bc594b17aa7" />

Depending on the client's requirement, rest of the audit files can be deleted.

To see and delete the number of audit files, 

<img width="758" height="122" alt="file system monitoring 4" src="https://github.com/user-attachments/assets/3444ad15-e1b1-4584-8d53-e0acb777b487" />

# .trc & .trm files

.trc file is an elaborated details mentioned in this file done by a server process, user process or background process. It is a trace file.

.trm files keep information about .trc files.

<img width="744" height="247" alt="file system monitoring 5 1" src="https://github.com/user-attachments/assets/4320d9cd-dce7-4083-be72-b190b01c68c0" />

<img width="791" height="459" alt="file system monitoring 6" src="https://github.com/user-attachments/assets/c8a321b8-7614-4427-9f2e-b7982fd6588e" />

To delete the trace files keeping 30 days retaintion (as per the client)

<img width="769" height="74" alt="file system monitoring 7 1" src="https://github.com/user-attachments/assets/e8473335-ed85-43e9-b782-37a07552e2f4" />

# Cron setup for deletion trc trm aud logs



