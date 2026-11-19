# Oracle ASM (Automatic Storage Management)

ASM is Oracle’s integrated volume manager and file system for Oracle Database files. It sits between the database and raw disks, replacing third-party volume managers and file systems. It was introduced in Oracle 10g and is a core part of Grid Infrastructure.

Oracle ASM (Automatic Storage Management) is an Oracle storage management solution used to manage database files such as datafiles, control files, online redo logs, and archive logs.

ASM is commonly used in Oracle Database environments to provide efficient storage management, redundancy, and performance.

<img width="575" height="322" alt="ASM theory 1" src="https://github.com/user-attachments/assets/ee4c4a2d-0f60-4ad4-9761-c8a92676262a" />

<img width="574" height="323" alt="ASM theory 2 1" src="https://github.com/user-attachments/assets/65f864d8-c58a-4dc4-8a65-3f140390f0b6" />

<img width="573" height="322" alt="ASM theory 3 1" src="https://github.com/user-attachments/assets/30bf29d4-613a-4f40-baa9-3090c1b5c529" />

As Oracle ASM Filesystem does not mount on the OS, to monitor the ASM file system, _**df -h**_  can't be used. 

To monitor ASM storage, the command needs to run is _**lsblk -mf**_

<img width="786" height="252" alt="ASM basic queries 1 2" src="https://github.com/user-attachments/assets/9e185bc3-e079-4928-843f-ab4d7778297b" />

To login to ASM environment needs to be set for it.

<img width="529" height="58" alt="ASM basic queries 1 3" src="https://github.com/user-attachments/assets/98a4bd77-68aa-44fc-93c1-2579b94b677f" />
<img width="791" height="145" alt="ASM basic queries 1 4" src="https://github.com/user-attachments/assets/d90eef14-e34a-44ad-87ed-6c900bdf848c" />


ASMCMD (Automatic Storage Management Command-Line Utility) is an Oracle command-line utility used by DBAs to manage and monitor ASM storage.

It is similar to Linux commands such as ls, cd, mkdir, cp, and rm, but it works with ASM disk groups instead of normal filesystem directories.


