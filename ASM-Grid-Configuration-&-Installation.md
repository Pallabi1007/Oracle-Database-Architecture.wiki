# Prerequisites

<img width="1920" height="244" alt="package installation (ASM) 1" src="https://github.com/user-attachments/assets/17353a0f-7430-44da-adb9-ed251f9ca3d8" />

<img width="1082" height="262" alt="package installation (ASM) 2" src="https://github.com/user-attachments/assets/d615efa2-04d6-4399-9143-d6be4966d5f5" />

<img width="1670" height="273" alt="kmod oracleasm prerequisite installation (ASM)" src="https://github.com/user-attachments/assets/2a781e6f-5c35-4f00-baf7-edc0f6532128" />

# Add below OS groups and add asmdba as secondary group to oracle user. Then create Grid user and set password 

<img width="1565" height="627" alt="addition of os groups grid user creation and  change password (ASM)" src="https://github.com/user-attachments/assets/189b46d3-8ae6-4e17-b820-f650a269c1a6" />

# Create the Directories for Oracle Grid installation

<img width="1045" height="225" alt="Create the Directories for Oracle Grid installation (ASM)" src="https://github.com/user-attachments/assets/3b3acc79-ec93-4ca3-ad69-c7c9a08d31b7" />

# Create the Directories for Oracle Database installation

<img width="1124" height="126" alt="Create the Directories for Oracle Database installation (ASM)" src="https://github.com/user-attachments/assets/59608673-5701-4f33-84fd-f3dda872f69b" />

#Configure oracleasm

<img width="1058" height="463" alt="Configure Oracle ASM (ASM)" src="https://github.com/user-attachments/assets/014ee113-f972-4c4c-817e-6cf404038164" />

# Load / initiate Oracle ASM

<img width="1313" height="243" alt="initiate oracle asm (ASM)" src="https://github.com/user-attachments/assets/b5ba7716-0441-4fc5-a716-89732a008dfb" />

# Add 40 GB HDD to virtual machine which we will use to create 2 partitions of 20GB each for our ASM disks.

<img width="927" height="238" alt="storage addition 1" src="https://github.com/user-attachments/assets/4b87035f-5ce3-4d86-bc53-8b59009d7aff" />

<img width="247" height="160" alt="storage addition 2" src="https://github.com/user-attachments/assets/5587fb96-fd89-4a16-9e1b-0f31142cc27c" />

<img width="606" height="365" alt="storage addition 3" src="https://github.com/user-attachments/assets/03ffc5bb-1942-4586-ab96-9bebe5add3a7" />

<img width="576" height="376" alt="storage addition 4" src="https://github.com/user-attachments/assets/801e02ec-3eac-49db-8e56-7ca27f7c3ae1" />

<img width="954" height="542" alt="storage addition 5" src="https://github.com/user-attachments/assets/5eebcea0-af72-406f-a5dc-5e0635c8fb8e" />

# Disk Partition
Listdown the disks to check the new disk is showing or not

<img width="1920" height="736" alt="command to list down disks" src="https://github.com/user-attachments/assets/d0f01446-46b8-481f-9ac2-ea8d7faad613" />

As we need to have atleast 2 disk partitions  for ASM allocation, 

<img width="1920" height="823" alt="disk partitioning" src="https://github.com/user-attachments/assets/e45b679c-0c63-4a95-bae7-ef31d2450bbd" />

<img width="1920" height="306" alt="disk partitioning 1 1" src="https://github.com/user-attachments/assets/f94f61f1-dd7d-4187-b63a-f602e8690d60" />

<img width="1920" height="550" alt="save the disk partitioning and contnue" src="https://github.com/user-attachments/assets/abf72d34-a097-48a1-bffc-c24aa7c1417f" />

By doing **fdisk -l**  2 partions under /dev/sdc will be showing

<img width="1920" height="460" alt="disk partitioning is showing under the new disk" src="https://github.com/user-attachments/assets/de460b33-5c45-4cb2-bcdf-2623b2a6c89c" />

# Now for each partition separate ASM disks need to be created by doing

  **#oracleasm createdisk DATA /dev/sdc1**
  **#oracleasm createdisk FRA /dev/sdc2**

# Now to check for both ASM disks created  a commanad need to be triggered

       ** oracleasm listdisks**

<img width="1920" height="199" alt="list disks" src="https://github.com/user-attachments/assets/f27b8c50-6664-427f-832d-480e4bf338f5" />


# Grid Installation

Now the machine is ready for grid installation

Login to grid user

<img width="1920" height="628" alt="connecting to grid user" src="https://github.com/user-attachments/assets/ab40768a-f7c0-4b41-9f8e-cbfc717b3ea8" />

Now run the file named **gridSetup.sh**

<img width="596" height="68" alt="running gridsetup sh" src="https://github.com/user-attachments/assets/a9e55f06-0791-4fe4-a633-d4e4175e1219" />

# The following steps given in the image should be followed one after another

<img width="602" height="474" alt="grid infrastructure 19c installation 1" src="https://github.com/user-attachments/assets/c6ec7437-9ed8-4fe9-8824-c33a7b21642b" />

<img width="597" height="473" alt="grid infrastructure 19c installation 2 1" src="https://github.com/user-attachments/assets/8b6235ec-32da-49ad-b35f-8bdd90e4440a" />

<img width="596" height="470" alt="grid infrastructure 19c installation 3" src="https://github.com/user-attachments/assets/2d1d9b13-a23c-419b-9d9f-ab29383309fd" />

<img width="599" height="470" alt="grid infrastructure 19c installation 4" src="https://github.com/user-attachments/assets/7fa0e648-97b2-4dbf-957b-78ae0908de04" />

<img width="596" height="470" alt="grid infrastructure 19c installation 6" src="https://github.com/user-attachments/assets/5f278341-2ca4-4760-a628-bc5d701d1408" />

<img width="598" height="473" alt="grid infrastructure 19c installation 7" src="https://github.com/user-attachments/assets/b17b8d76-92dc-41bf-9a90-83d1a38d1af8" />

<img width="601" height="475" alt="grid infrastructure 19c installation 8" src="https://github.com/user-attachments/assets/76b66aaa-8dde-4165-a49b-20690a46daad" />

<img width="599" height="473" alt="grid infrastructure 19c installation 9" src="https://github.com/user-attachments/assets/5a71cce6-3c71-45c3-8ef0-821640cbce79" />

<img width="605" height="475" alt="grid infrastructure 19c installation 10" src="https://github.com/user-attachments/assets/e1779a1c-e176-4c66-9053-8c5ae99ae089" />

<img width="603" height="470" alt="grid infrastructure 19c installation 11" src="https://github.com/user-attachments/assets/cee8e3a9-e2ba-455d-bba0-f26a4a50869d" />

<img width="599" height="473" alt="grid infrastructure 19c installation 12" src="https://github.com/user-attachments/assets/98544512-5724-42dc-995a-837de2041f1f" />

<img width="598" height="469" alt="grid infrastructure 19c installation 13" src="https://github.com/user-attachments/assets/e5200863-588e-4652-a023-1735d4a2a2db" />

<img width="601" height="472" alt="grid infrastructure 19c installation 14" src="https://github.com/user-attachments/assets/471c81e0-6c70-4ee5-8c85-f5ff3876d0fa" />

<img width="596" height="470" alt="grid infrastructure 19c installation 15" src="https://github.com/user-attachments/assets/b12bca3b-1b6c-4484-a999-0d764bce79c5" />


