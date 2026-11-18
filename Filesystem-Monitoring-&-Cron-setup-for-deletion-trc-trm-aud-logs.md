In Oracle DBA administration, filesystem monitoring is important because trace files, trace metadata files and audit files continuously consume disk space.

We will configure two things in the Oracle Linux 7.9 / Oracle Database 19c lab:

1. Filesystem monitoring: Monitor disk utilization and identify filesystems approaching 80% or 90%.

2. Automatic cleanup using Cron: Schedule cleanup of old .trc, .trm and .aud files.

**To monitor file system**

<img width="721" height="183" alt="file system monitoring 1" src="https://github.com/user-attachments/assets/98684098-3b3a-4da5-8897-329916dbf669" />

