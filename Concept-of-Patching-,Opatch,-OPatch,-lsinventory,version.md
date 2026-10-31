# 1. What is Patching?
Patching is the process of applying software updates to an existing Oracle Database installation to fix bugs, security vulnerabilities, performance issues and other software-related problems.
Oracle regularly releases patches to maintain database stability, security and reliability.

Suppose Oracle Database 19c was installed with the base version 19.3.0.0.0
Later Oracle updates or provides patches every quaterly basis

- January
- April
- July
- October

19.3 RU was introduced by Oracle in April 2019. Then in July the patch released version was 19.4. Again in October it was 19.5 and in January 2020 it was 19.6 RU. Continuing like this 19.15 RU was released in April.2022 and the simple calculation will continue like this.

By applying the appropriate patches, one can update the existing Oracle installation without installing the entire database software again.

# 1.1. Why is patching required?
1. To fix database bugs.
2. To resolve security vulnerabilities.
3. To improve database performance.
4. To fix known Oracle software issues.
5. To improve database stability.
6. To maintain Oracle software support and compatibility.

Before start the patching activity the user must read the Readme.txt file included in opatch file, look for any prereq. steps/ post installation steps and DB related changes. Also, the user must have the correct opatch version required by this patch.

# 2. What is OPatch?
OPatch is an Oracle utility used to apply and and manage patches.It is a command-line utility provided by Oracle.

OPatch location: **$ORACLE_HOME/OPatc**h

#. 2.1. What is OPatch Version?
OPatch itself has a version, just like Oracle Database software.

The OPatch version indicates which version of the patching utility is installed in your Oracle Home.

Command to check OPatch version: **$ORACLE_HOME/OPatch/opatch version**

<img width="1920" height="358" alt="opatch utility version" src="https://github.com/user-attachments/assets/1302710e-93b2-4111-b6ed-d7c5b6b6ce13" />



# 3. opatch
opatch is the actual executable command used to run the OPatch utility.
opatch is a file which includes all the information regarding patching activity. Inside this file the actual patch is present which will be applied

# 3.1. What is lsinventory?
lsinventory is an OPatch command used to display the inventory information of an Oracle Home.

It helps identify:
- Oracle Home location.
- Oracle software version.
- Installed Oracle components.
- Applied patch IDs.
- Patch descriptions.
- Patch installation dates.

 Command to check the current opatch released version: ** $ORACLE_HOME/OPatch/opatch lsinv|grep desc**

<img width="1920" height="199" alt="current patch version 1" src="https://github.com/user-attachments/assets/eaae11c4-680c-44c3-8d49-f0e204bf535a" />

Command to retrieve all the information regarding patching activity : **$ORACLE_HOME/OPatch/opatch lsinventory** or **./opatch lsinventory** inside OPatch location
