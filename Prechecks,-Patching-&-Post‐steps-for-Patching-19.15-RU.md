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
Apply the patch using OPatch

Execute **$ORACLE_HOME/OPatch/opatch apply**

# Postpatching

- Start DB
- Start Listener
- Start application
- Run datapatch -verbose

