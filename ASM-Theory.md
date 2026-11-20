# Oracle ASM (Automatic Storage Management)

ASM is Oracle’s integrated volume manager and file system for Oracle Database files. It sits between the database and raw disks, replacing third-party volume managers and file systems. It was introduced in Oracle 10g and is a core part of Grid Infrastructure.

Oracle ASM (Automatic Storage Management) is an Oracle storage management solution used to manage database files such as datafiles, control files, online redo logs, and archive logs.

ASM is commonly used in Oracle Database environments to provide efficient storage management, redundancy, and performance.

<img width="575" height="322" alt="ASM theory 1" src="https://github.com/user-attachments/assets/ee4c4a2d-0f60-4ad4-9761-c8a92676262a" />

<img width="574" height="323" alt="ASM theory 2 1" src="https://github.com/user-attachments/assets/65f864d8-c58a-4dc4-8a65-3f140390f0b6" />

<img width="573" height="322" alt="ASM theory 3 1" src="https://github.com/user-attachments/assets/30bf29d4-613a-4f40-baa9-3090c1b5c529" />

# ASM Instance

ASM instance: A special lightweight instance (SID +ASM) with an SGA and background processes but no database of its own. It manages disk group metadata and tells database instances where file extents live. Database instances read and write data directly to disks, so ASM is not in the I/O path.

ASM is a control path, not a data path.

In simple words:
- The Database instance manages database operations.
- The ASM instance manages database storage.
- ASM provides the database with access to files stored in ASM disk groups.

In the servers, there will be 2 users, oracle user for normal database operations and grid user for ASM operations. ASM has separate instance from the Database

<img width="700" height="85" alt="ASM basic queries 1 7" src="https://github.com/user-attachments/assets/3b488b4e-286d-4ab4-9f30-7d21638857c3" />

As Oracle ASM Filesystem does not mount on the OS, to monitor the ASM file system, _**df -h**_  can't be used. 

To monitor ASM storage, the command needs to run is _**lsblk -mf**_

<img width="786" height="252" alt="ASM basic queries 1 2" src="https://github.com/user-attachments/assets/9e185bc3-e079-4928-843f-ab4d7778297b" />

To login to ASM environment needs to be set for it.

<img width="736" height="176" alt="asm environment 1" src="https://github.com/user-attachments/assets/903cb8a2-f41f-485c-9de2-c8626d8966d6" />

ASM has its own parameter file.

ASM doesn't have a control file or data files only parameter files.

To see the parameters;

<img width="736" height="109" alt="ASM parameter" src="https://github.com/user-attachments/assets/7447f822-d452-4a75-8590-c16bc43a39b5" />
<img width="665" height="83" alt="ASM basic queries 1 5" src="https://github.com/user-attachments/assets/2501e480-b624-4150-9be0-baced1b75bc0" />

<img width="794" height="448" alt="ASM basic queries 1 6" src="https://github.com/user-attachments/assets/7e879c65-f0c0-43d8-9afb-79f99f2f844f" />

# Disk Group

Disk groups: The basic unit of management. A disk group is a collection of disks managed as one logical unit, and the database sees only the disk group name (e.g., +DATA, +FRA).

<img width="196" height="220" alt="ASM theory 5" src="https://github.com/user-attachments/assets/6627143b-6b49-4f8d-8770-1fdab21ce950" />

ASMCMD (Automatic Storage Management Command-Line Utility) is an Oracle command-line utility used by DBAs to manage and monitor ASM storage.

It is similar to Linux commands such as ls, cd, mkdir, cp, and rm, but it works with ASM disk groups instead of normal filesystem directories.

<img width="786" height="126" alt="ASMCMD query 1" src="https://github.com/user-attachments/assets/a678b3ae-12ac-4c6b-b834-505612c7edf8" />
At the time of ASM installation there was a diskgroup partitioning occured. But only one diskgroup was added to the ASM.

As only one diskgroup was configured at the time of database configuration but the disk was partitioned into 2 diskgroups, hence the header status of  2nd one will show as PROVISIONED

<img width="522" height="396" alt="database configuration (ASM) 7" src="https://github.com/user-attachments/assets/6fa27626-3c8e-4a7c-9605-c7f77e366424" />

<img width="792" height="204" alt="asmca" src="https://github.com/user-attachments/assets/737c65d5-3840-483b-9057-149453615983" />

Now to create another diskgroup, help of an utility tool is needed which is called **ASMCA**

<img width="566" height="321" alt="ASM theory 6" src="https://github.com/user-attachments/assets/83cfcffb-135a-4810-ab0c-ffb72f54abf1" />

Login in as grid user and go inside /u01/app/grid/product/19/grid/bin, there is a executable file named ASMCA which is a GUI tool for Grid user and it open the  ASM Configuration Assistant

<img width="710" height="474" alt="asmca 1" src="https://github.com/user-attachments/assets/e4061cb6-65c1-4f35-839f-3925951c2965" />

<img width="710" height="478" alt="asmca 2" src="https://github.com/user-attachments/assets/fcbdc7cf-d494-4da6-83d8-93ea688758bc" />

<img width="715" height="470" alt="asmca 3 1" src="https://github.com/user-attachments/assets/57f039e7-f210-4ede-b205-5f2ea504916e" />

<img width="709" height="469" alt="asmca 4" src="https://github.com/user-attachments/assets/8a56405a-274d-4401-acbc-79a9cac851cd" />

<img width="712" height="469" alt="asmca 5" src="https://github.com/user-attachments/assets/163b051e-1390-4e2a-a9bd-903d7af0ff08" />

Now after creating another diskgroup named '_**FRA**_'

<img width="1582" height="880" alt="image" src="https://github.com/user-attachments/assets/f1b3ca4d-1e50-4351-9859-c4cd350210a7" />

<img width="793" height="118" alt="ASM basic queries 8 1(asm monitoring)" src="https://github.com/user-attachments/assets/2e3a1fa9-5bb2-4faa-be27-0fbd7caef196" />

MOUNTED means the disk group is available to ASM clients.

Diskgroups also can be dismounted and dropped. But the diskgroup which is in use can not be dismounted

<img width="566" height="322" alt="ASM theory 11" src="https://github.com/user-attachments/assets/f1ecf86b-080e-4a88-bd5b-dc401828732f" />

<img width="568" height="321" alt="ASM theory 12" src="https://github.com/user-attachments/assets/34d6389b-57b9-43b9-ba9e-3987dfddc944" />

<img width="791" height="115" alt="ASM basic queries 7(diskgroup dismount)" src="https://github.com/user-attachments/assets/58f200d6-172c-46b9-8754-c056ce40d8cd" />

# Redundancy level

ASM supports four redundancy types.

 - External Redundancy
 - Normal Redundancy
 - High Redundancy
 - Flex

**1. External Redundancy**

<img width="542" height="317" alt="ASM theory 8" src="https://github.com/user-attachments/assets/3ffb8a70-f2ce-40ee-aa76-97d39c58c118" />

 - ASM does not provide mirroring.
 - Storage protection is provided by the external storage system.
 - Requires less ASM disk space.

**2. Normal Redundancy**

<img width="571" height="320" alt="ASM theory 9" src="https://github.com/user-attachments/assets/e69739e7-b27f-4f06-9285-f4f693aec2f1" />

- ASM provides two-way mirroring.
- Maintains two copies of data.
- Requires sufficient independent failure groups.

**3. High Redundancy**

<img width="570" height="323" alt="ASM theory 10" src="https://github.com/user-attachments/assets/04811e92-b7af-429a-956f-edc8263599ac" />

- ASM provides three-way mirroring.
- Maintains three copies of data.
- Requires sufficient independent failure groups.

**4. Flex**

Flex is a new concept as of now. This will provide you 2 or 3 way of mirroring or duplicacy.
But we already have Normal for 2 and High for 3. Flex offers some additional features like it does the mirroring in microway.

# How ASM Works with the Database

Oracle ASM works as a storage manager between the Oracle Database instance and the physical disks.The database never talks to raw disks through a file system. Instead, it asks the ASM instance where its data lives, then does the I/O itself, directly to the disks.

**Step by step: what happens**

_**1. Database startup and connection**_

- The database instance starts and sees that its control_file, db_create_file_dest, etc. point to disk groups like +DATA.

- The ASMB background process (ASM Background) connects to the ASM instance and registers the database as an ASM client (visible in V$ASM_CLIENT).

- ASMB keeps this connection open for the life of the instance, exchanging metadata and heartbeats.

_**2. Opening a file**_

When the database opens a datafile such as **+DATA/orcl/datafile/users.259.123456:**

- The database asks ASM for the file’s extent map.

- ASM replies with which disks and which allocation units hold each extent (including mirror copies).

- The database caches this map in its SGA.

_**3. Reading and writing data**_

- Reads and writes go straight from the database processes to the disks, using the cached extent map.

- DBWR, LGWR, and server processes issue the I/O. ASM isn’t involved.

_**4. Rebalancing and changes in layout**_

- If you add or drop disks, ASM moves extents in the background.

- The RBAL process in the database instance (and ASM instance) coordinates; in ASM, ARBn slave processes do the actual extent moves.

- ASM notifies the database of extent map changes so it always reads from the correct location. Applications and sessions are unaffected.

# Comparison between Grid/ASM environment & Oracle Database environment

1. Grid/ASM environment – where you manage ASM instances, disk groups, and physical storage.

   Oracle Database environment – where you create tablespaces, datafiles, tables, and perform database operations using ASM storage.

2. Grid/ASM environment - For sql prompt, the command is sqlplus / as **sysasm**

   Oracle Database environment - For sql prompt, the command is sqlplus / as **sysdba**

3. Grid/ASM environment - Login should be with Grid user

   Oracle Database environment - Login should be with Oracle user

4. Grid/ASM environment - There is no control file

   Oracle Database environment - There are 2 control files

5. Grid/ASM environment - Shu immediate will dismount the diskgroups first and then ASM instance will be shut down.
   
   Oracle Database environment - Shu immediate will close the DB, then dismount the DB and finally the Oracle instance will be shut down.

6. Grid/ASM environment - Alert log location (/u02/app/grid/product/19/grid_base/diag/asm/+asm/+asm/trace/alert_+ASM.log)

   Oracle Database environment - Alert log location (/u02/app/oracle/diag/rdbms/orcl02/orcl02/trace/alert_orcl02.log

# How Database File gets saved in ASM (DB Name - ORCL02)

<img width="794" height="110" alt="ASM basic queries 3 2(tablespace creation)" src="https://github.com/user-attachments/assets/23bc7008-6c1c-49e7-a8e6-19322a2b1d53" />

<img width="792" height="146" alt="ASM basic queries 2 1" src="https://github.com/user-attachments/assets/44867b3d-144a-4e19-9ca6-f9b5ea6d51dc" />

The naming convention of datafile is designed by Oracle only which is a combination of two numbers separated by a dot.This number is generated by OMF(Oracle Managed File). No-one can change the name of the datafile. ASM is designed in a way that a single Disk can be used by multiple databases, so a single disk will have multiple system, susaux, users etc datafiles, so this id is a specific id required to recognize which datafile belongs to which database.

# Creating new Tablespace and datafile in ASM Configured Database

<img width="794" height="334" alt="ASM basic queries 3 3(tablespace creation)" src="https://github.com/user-attachments/assets/3ec62f19-cfb6-4f22-ac52-ef63e0a19e87" />

When a tablespace created with datafile named 'DATA' instead of '+DATA' mistakenly, the data file should not be removed but moved inside '+DATA'.

<img width="793" height="441" alt="ASM basic queries 3 1(tablespace creation)" src="https://github.com/user-attachments/assets/22318770-5e6d-4e9b-a058-dd27d8ea586a" />

# Database–ASM Relationship in Oracle 19c

The relationship between an Oracle Database and ASM (Automatic Storage Management) is that the Database manages data, while ASM manages the storage where database files are physically stored.

Both work together, but they perform different responsibilities.

Let's understand this from an Oracle DBA perspective usingOracle 19c lab (+ASM and orcl02).

_**What happens when the database starts?**_

**The sequence is:**

1. ASM starts - +ASM instance starts and mounts its disk groups. (crsctl start has)

2. Database NOMOUNT - Database reads its initialization parameters. (srvctl start database -d orcl02)

3. Database MOUNT - Database accesses its control files from ASM.

4. Database OPEN - Database accesses datafiles and online redo logs.

# Startup and shutdown process of ASM & ASM Configured DB

Whenever database is starting make sure ASM instance is up and running.

While stoping the services 1st stop the DB and then the +ASM.

If DB will be started before the +ASM, it will show falure in processing because the parameters of DB is inside +DATA and if +ASM is down that means the parameter files are dismounted. Hence unable to start the DB.

<img width="768" height="245" alt="startup process of ASM and database " src="https://github.com/user-attachments/assets/66a94aa9-b5a2-4b66-bfa8-037c9a34760d" />

<img width="794" height="399" alt="shutdown process of ASM and database" src="https://github.com/user-attachments/assets/5bd9d869-f4bb-4544-a4da-3cf58dc5bb8b" />

_**To check the services of all configuration,**_ 

<img width="791" height="443" alt="ASM basic queries 4(crsctl stat res-t)" src="https://github.com/user-attachments/assets/8e3258bb-3d43-4539-a7c0-d1de70021ab4" />

_**To know all the details of DB configured with ASM,**_

<img width="779" height="274" alt="ASM basic queries 5(srvctl  configured database details)" src="https://github.com/user-attachments/assets/276c65a4-ff1c-4534-a976-b44218992ecf" />

Sometimes when DB is down (e.g. at the time of patching), and again when the server gets reboot, all services should be down. But ASM automatically gets started. In this case to keep the ASM down till the DB gets up, a command needed to be run _**"crsctl disable has"**_.

It will only be up when someone will enable it with command _**"crsctl enable has"**_.
