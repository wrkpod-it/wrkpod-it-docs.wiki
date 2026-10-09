DOS
dism /online /export-driver /destination:"D:\BackupDrivers"

Important: Change D:\BackupDrivers to an actual external drive letter or separate partition (e.g., E:\BackupDrivers or F:\BackupDrivers). Do not back them up to your C: drive, as reformatting will wipe them.

Step-by-Step Instructions
1.Connect an External Drive:Prerequisite.Plug in a USB flash drive or external hard drive with at least 5-10 GB of free space. Open This PC in File Explorer and note its drive letter (e.g., D:, E:, or F:).

2.Open Command Prompt as Administrator:Press the Windows Key, type cmd, right-click Command Prompt, and select Run as administrator. Click Yes if prompted by User Account Control (UAC).

3.Create the Backup Folder:In the Command Prompt window, create a dedicated folder on your external drive by running (replace D: with your external drive letter):
DOS
mkdir D:\BackupDrivers

4.Export Installed Drivers
Execute the export command:
DOS
dism /online /export-driver /destination:"D:\BackupDrivers"

DISM will scan your Windows image and copy all third-party INF driver packages (Wi-Fi, Bluetooth, Audio, Intel Graphics, Chipset, touchpad, etc.) into individual subfolders.

Verification: When finished, the terminal will display "The operation completed successfully." Check the destination folder to confirm it contains folders with .inf and .sys files.

5.Reinstall Drivers After Formatting
After reinstalling Windows on your Dell Ultra 5, open Command Prompt as Administrator again, plug in your external drive, and run:
DOS
pnputil /add-driver "D:\BackupDrivers\*.inf" /subdirs /install

Verification: Check Device Manager (Win + X > Device Manager) to confirm all unrecognized devices or yellow warning exclamation marks have cleared.




