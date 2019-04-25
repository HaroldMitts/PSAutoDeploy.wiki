# Determine WMI values for a device
In order to setup driver files in the correct folder names, so that PSAutoDeploy.ps1 or other scripts like the driver injection script can find them, you need to run a few commands to see what the device manufacturer has entered into the BIOS or UEFI tables, for each device. This can be done rather easily using WMIC, from within a running Windows installation by running the following commands;

### This page has a command script which will determine the values using WMIC. 
https://github.com/HaroldMitts/Offline-DI/blob/master/BIOS-Values.cmd

## The following are PowerShell commands you can use to determine the values for manuufacturer, model, and OS architecture;

`$SysManufacturer = (Get-WmiObject -Class:Win32_ComputerSystem).Manufacturer; Write-Host "PC Manufacturer: " -NoNewline; Write-Host "$SysManufacturer"`

`$SysModel = (Get-WmiObject -Class:Win32_ComputerSystem).Model; Write-Host "PC Model: " -NoNewline; Write-Host "$SysModel"`

`$OSArch = (Get-WmiObject Win32_OperatingSystem).OSArchitecture; Write-Host "OS Architecture: " -NoNewline; Write-Host "$OSArch"`


Alternatively, you can also run these same commands from within WinPE, but the WinPE will need to have the optional components added so that it supports running WMI queries. More details and example script can be found here: https://github.com/HaroldMitts/Build-CustomPE