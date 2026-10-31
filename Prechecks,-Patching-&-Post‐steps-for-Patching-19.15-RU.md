# Prechecks: Verify that the database and Oracle Home are ready for patching.

- Download patch and OPatch Utility
- Upgrade OPatch Utility version to 12.2.0.1.29 or later to aplly this patch (19.15 RU)
- change ownership to oracle:oinstall to patch & OPatch
- check system space availability (min 8GB)
- Validation of Oracle Inventory

**$ <ORACLE_HOME>/OPatch/opatch lsinventory -detail -oh <ORACLE_HOME>**

- Run OPatch Conflict Check

Determine whether any currently installed one-off patches conflict with this patch 33803476 as follows:

**% $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33806152**

**% $ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATCH_LOCATION>/33803476/33815596**

- Run OPatch System Space Check
For Oracle home, as home user:

Create file /tmp/patch_list_dbhome.txt with the following content:

% cat /tmp/patch_list_dbhome.txt

<UNZIPPED_PATCH_LOCATION>/33803476/33806152

<UNZIPPED_PATCH_LOCATION>/33803476/33815596

Run OPatch command to check if enough free space is available in the Oracle home:

**% $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt**
The command output reports pass and fail messages as per the system space availability:

- DB Status
- archivelog Status
- Force logging enabled
- Invalid Objects - utlrp.sql
- purge recyclebin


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

