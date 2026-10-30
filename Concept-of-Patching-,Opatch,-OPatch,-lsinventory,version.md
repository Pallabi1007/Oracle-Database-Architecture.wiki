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

# What is OPatch?
OPatch is an Oracle utility used to apply and and manage patches.It is a command-line utility provided by Oracle.

OPatch location: $ORACLE_HOME/OPatch