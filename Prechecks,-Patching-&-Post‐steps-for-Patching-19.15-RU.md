# Prechecks: Verify that the database and Oracle Home are ready for patching.

- Download patch and OPatch Utility

Download Patches and Opatch from metalink (MOS website)

- **Upgrade OPatch Utility version to 12.2.0.1.29 or later to apply this patch (19.15 RU)**

<img width="1920" height="323" alt="upgrade OPatch utility version" src="https://github.com/user-attachments/assets/d1eac9c3-bfbe-4d65-a183-af0722261c4d" />

- **change ownership to oracle:oinstall to patch & OPatch**

<img width="1920" height="199" alt="changing ownership of OPatch and patch" src="https://github.com/user-attachments/assets/444dd100-29d7-48be-914b-bfe62ff4a203" />
<img width="1920" height="199" alt="ownership of OPatch utility changed to oracle 1" src="https://github.com/user-attachments/assets/92446e2f-6a84-434d-bd8d-356f94f099d2" />

- **check system space availability (min 8GB)**
-** Validation of Oracle Inventory**

**$ <ORACLE_HOME>/OPatch/opatch lsinventory -detail -oh <ORACLE_HOME>**

<img width="1920" height="308" alt="validation of OPatch lsinventory" src="https://github.com/user-attachments/assets/0e6dac7a-5233-480e-9e87-7352326da9d5" />

- Run OPatch Conflict Check

Determine whether any currently installed one-off patches conflict with this patch 33803476 as follows:

**% $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33806152**

<img width="1920" height="657" alt="conflict check 1" src="https://github.com/user-attachments/assets/eb4590dc-3e6b-43e1-9c51-24c14d486d2e" />


**% $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815596**

<img width="1920" height="587" alt="conflict check 2" src="https://github.com/user-attachments/assets/0cb7bf1f-6b7b-46ad-ac17-79fae1c1fee7" />


- Run OPatch System Space Check
For Oracle home, as home user:

Create file /tmp/patch_list_dbhome.txt with the following content:

% cat /tmp/patch_list_dbhome.txt

<UNZIPPED_PATCH_LOCATION>/33803476/33806152

<UNZIPPED_PATCH_LOCATION>/33803476/33815596

<img width="1920" height="239" alt="content of txt file" src="https://github.com/user-attachments/assets/4240e8db-ad20-408f-a57b-3b8266477a7c" />


Run OPatch command to check if enough free space is available in the Oracle home:

**% $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt**

The command output reports pass and fail messages as per the system space availability:

<img width="1920" height="637" alt="running the txt file having patch locations" src="https://github.com/user-attachments/assets/2feba434-0a58-408f-8ff4-86f4354a369d" />

- DB Status
- archivelog Status
- Force logging enabled

<img width="1920" height="1012" alt="important queries before patching" src="https://github.com/user-attachments/assets/769d5339-3036-48ab-af85-e2d9cc81111e" />

- Invalid Objects - utlrp.sql

<img width="1920" height="651" alt="searching and revalidate invalid objects" src="https://github.com/user-attachments/assets/271ca742-5a19-4797-b4d6-e2c4daab23a9" />

- purge recyclebin

<img width="1920" height="787" alt="purge recyclebin for patching" src="https://github.com/user-attachments/assets/6f5c0619-17f0-4406-923b-0f1ac8ad0ec5" />

# Patching (Downtime of 2-3 hours)

- DB Down
- Listener Down
- Applications Down
- No LRTs'

<img width="1920" height="232" alt="patching failed due to database up and running" src="https://github.com/user-attachments/assets/77bd97ea-ddd1-4d13-a5b9-5eca120529ac" />

For applying patch screen installation is necessary

<img width="1920" height="1012" alt="screen installation for patch apply" src="https://github.com/user-attachments/assets/ba375507-465c-4ee2-8256-401f5c8a027c" />

After screen installation a screen session needs to be started which needs a naming convension

<img width="1254" height="130" alt="name  screen session" src="https://github.com/user-attachments/assets/14f263bb-8b52-439e-8a3c-fb6a9da2782d" />

<img width="1570" height="235" alt="screen session" src="https://github.com/user-attachments/assets/92678d72-c7ff-4cc6-894d-d90b879bc925" />

Apply the patch using OPatch

Execute **$ORACLE_HOME/OPatch/opatch apply**

<img width="1920" height="810" alt="applying patch for 33806152" src="https://github.com/user-attachments/assets/dc0fb507-82b3-4f54-89b5-a66523e7b820" />

<img width="1920" height="339" alt="image" src="https://github.com/user-attachments/assets/1cfd5a82-e3ca-4de0-b088-23bf14ecd7d8" />

# Postpatching

- Start DB
- Start Listener
- Start application
- Run datapatch -verbose

After starting the DB it is showing the current version is **19.15.0.0.0**

<img width="1920" height="438" alt="Patch apply successfully shown" src="https://github.com/user-attachments/assets/c4425394-d1a9-4fec-95de-3992e17b4c8c" />


But when the dba_registry_sqlpatch is triggered, here the current patch is not updadated and the previous one is showing.

<img width="1920" height="329" alt="current patch is not showing" src="https://github.com/user-attachments/assets/61da9732-8557-47be-af48-1404d7ecbc84" />

<img width="1920" height="199" alt="datapatch verbose" src="https://github.com/user-attachments/assets/3bd497fd-a224-4415-be0f-2dabb07368b0" />

The command from the location $ORACLE_HOME/OPatch named "**./opatch -verbose**" updates the registry.

<img width="1920" height="454" alt="finally the recent patch is showing" src="https://github.com/user-attachments/assets/2ca86c41-0c32-4d77-8c68-240b37f12373" />

Finally the patch version 19.15 RU is updated successfully.