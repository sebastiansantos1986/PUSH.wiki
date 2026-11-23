# Installation

Developer: Sebastian Santos · Client 1.16.7 / Admin 1.16.11

Download the [current pilot packages](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.16.7-admin-1.16.11). Install Admin on the administrator’s workstation. Do not deploy it to employee Macs. Current client packages exclude JamfCheckIn; existing JamfCheckIn remains untouched.

A fresh standalone client installation uses paused/dry-run defaults. Build and activate a reviewed required campaign deliberately. For optional upgrades, publish the Self Service workflow with the included client/Mist prerequisites and enable its pilot separately. The offer repairs missing/older/damaged prerequisites on demand; a manual uninstall or policy-history reset is not the normal upgrade path.

[Current client installation guide](https://github.com/sebastiansantos1986/PUSH/blob/main/docs/CLIENT-INSTALL-GUIDE.txt) · [[Self Service]] · [[Configured Client Builder]]

Review signing/notarization, management profiles, hardware compatibility and authorization on your pilot. A configuration profile does not create a bootstrap token or replace upgrade authorization.
