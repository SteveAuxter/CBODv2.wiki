**Device Info**

The Asset ID (GAM:annotatedAssetId) option searches the local database first, and, assuming it locates an exact match, then proceeds to use Advanced GAM to query Google Workspace directly. While Advanced GAM is performing the query, there is typically a short delay while the information is gathered from Google Workspace. The intention of this search is for finding detailed information for a _single_ device.

The data that is gathered from Google Workspace includes data NOT found in the local database, such as: Last Sync, Last Enrollment Time, and Recent User List.

Command #1: `gam print cros fields annotatedAssetId,annotatedLocation,annotatedUser,bootMode,deviceLicenseType,firmwareVersion,firstEnrollmentTime,lastEnrollmentTime,lastKnownNetwork,lastSync,macAddress,model,notes,orgUnitPath,osVersion,platformVersion,serialNumber,status query asset_id:<Asset_ID_here>`

Command #2: `gam print crosactivity query asset_id:<Asset_ID_here> users`

**Clear Profiles**

The Clear Profiles sub-menu uses Advanced GAM to issue the "wipe_users" command to a device based on the Asset ID provided. The utility will query the local database first and then proceed with the command, assuming it finds a match.

Command: `gam issuecommand cros query asset_id:<Asset_ID_here> command wipe_users doit`

**Remote Powerwash**

The Remote Powerwash sub-menu uses Advanced GAM to issue the "powerwash" command to a device based on the Asset ID provided. The utility will query the local database first and then proceed with the command, assuming it finds a match.

Command: `gam issuecommand cros query asset_id:<Asset_ID_here> command remote_powerwash doit`

**Disable/Enable**

The Disable/Enable sub-menu uses Advanced GAM to issue the "disable" or "reenable" command to a device based on the Asset ID provided and if existing device status is ACTIVE or DISABLED, respectively. The utility will query the local database first and then proceed with the command, assuming it finds a match. This utility will also update the device status in the local database so that it matches the current Google device status.

Command #1: `gam info cros query asset_id:<Asset_ID_here> status`

Command #2, if status is ACTIVE: `gam update cros query "asset_id:<Asset_ID_here> status:ACTIVE" action disable`
Command #2, if status is DISABLED: `gam update cros query "asset_id:<Asset_ID_here> status:DISABLED" action reenable`

**Telemetry Data**

The Telemetry Data sub-menu will search for a device based on Asset ID and then display all the telemetry data (unformatted) about that device. This includes Info and Status Reports on items like battery, cpu, memory, networking and storage. Interestingly, the crostelemetry query _only_ works with Serial Number, so there is a device lookup done using the Asset ID that also gathers the Serial Number, which then makes the command work properly.

Command: `gam info crostelemetry <Serial_Number_here>`

**Help**

The Help sub-menu contains basic help information and also links back to this wiki page.

**Screenshots**

[[https://github.com/SteveAuxter/CBODimages/blob/main/CBODv2-assetid-main-250222.png|Asset ID results]]
