**Welcome to the CW Scripts MSP_MACS Wiki!**

**-------------------------------------**

**Note :** If you are running these Scripts locally on the Mac Workstation; be sure to use chmod
 - Run `chmod 755 ~/Path to Script/Script` in your Terminal; this will give the terminal permission to execute the file
 - Run `chmod 666 ~/Path to Script/Script` in your Terminal; this will enable editing the script file in Text Editor

**-------------------------------------**

A brief overview of each script available can be found below, as well as link to each script's respective project and wiki (if one is currently in progress / available) : 

 - **Mac Agent Scripts** :
   - [Mac-dmg-Install](https://github.com/CW-Khristos/MSP_MACS/blob/master/mac-dmg-install.sh) | Project | KB / Wiki
     - Used to deploy NCentral Mac Agent; can be executed remotely / locally on Mac Workstations to install Mac Agent
     - **Note :** I **have not tested** whether this can be used similarly to Re-Agent; and "re-configure" the Mac Agent to effectively "move" the Devices
   - [Mac_AgentReset](https://github.com/CW-Khristos/MSP_MACS/blob/master/Mac_AgentReset.sh) | Project | KB / Wiki
     - Stops Mac Agent, Re-Initializes Agent Data, Restarts Mac Agent

 - **MSP Backups** : 
   - [MSPBackupMac_Deploy](https://github.com/CW-Khristos/MSP_MACS/blob/master/MSPBackupMac_Deploy.sh) | Project | KB / Wiki
     - Used to deploy MSP Backup (Standalone) to target Mac Workstations in NCentral with Pro Licenses
     - You **must** obtain the Customer-Specific MSP Backup Package Name from the MSP Backups CMC Web Portal prior to scheduling MSPBackupMac_Deploy.sh
   - [Mac_MSPBackupRestart](https://github.com/CW-Khristos/MSP_MACS/blob/master/Mac_MSPBackupRestart.sh) | Project | KB / Wiki
     - Stops and Restarts Mac MSP Backup Client