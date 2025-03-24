# Upgrade vSphere ESXi

## 1. Verify Current Version
![checkver](https://www.nakivo.com/blog/wp-content/uploads/2020/07/Checking-the-current-ESXi-version-before-upgrade-1024x365.png)

## 2. Put bundle file to local datastore

## 3. Enable SSH
![enssh](https://vmiss.net/wp-content/uploads/2022/06/start-ssh-esxi-vsphere-host-client-1536x977.jpg)

## 4. Shutdown Guest VMs

## 5. Enter maintenance mode

## 6. Manipulate Upgrade

1. login with ssh
2. check bundle file info
```bash
$ esxcli software sources profile list -d /vmfs/volumes/TPEITPVM51-LOCAL/VMware-ESXi-7.0.3-20036589-HPE-703.0.0.10.9.1.5-Jul2022-depot.zip
Name                               Vendor                      Acceptance Level  Creation Time        Modification Time
---------------------------------  --------------------------  ----------------  -------------------  -------------------
HPE-Custom-AddOn_703.0.0.10.9.1-5  Hewlett Packard Enterprise  PartnerSupported  2022-07-08T00:59:39  2022-07-08T00:59:39
```
3. execute upgrade command
```bash
$ esxcli software profile update -d /vmfs/volumes/TPEITPVM51-LOCAL/VMware-ESXi-7.0.3-20036589-HPE-03.0.0.10.9.1.5-Jul2022-depot.zip -p HPE-Custom-AddOn_703.0.0.10.9.1-5
Update Result
   Message: The update completed successfully, but the system needs to be rebooted for the changes to be effective.
   Reboot Required: true
   VIBs Installed: BCM_bootbank_bnxtnet_219.0.29.0-1OEM.700.1.0.158
```
> It's take about 3 minutes
4. reboot esxi host

5. Verify Version

![result](images/esxiupgrade5.png)




## 7. Trouble Shooting
```bash
$ esxcli software profile update -d /vmfs/volumes/TPEITPVM51-LOCAL/VMware-ESXi-7.0.3-20036589-HPE-703.0.0.10.9.1.5-Jul2022-depot.zip -p HPE-Custom-AddOn_703.0.0.10.9.1-5
 [DependencyError]
 VIB HPE_bootbank_ssacli_4.15.6.0-6.7.0.7535516 requires esx-version << 7.0.0, but the requirement cannot be satisfied within the ImageProfile.
 Please refer to the log file for more details.
```
> Ref: https://communities.vmware.com/t5/ESXi-Discussions/ESXi-upgrade-to-7-0u1-missing-VIBS/td-p/2838817
```bash
$ esxcli software vib remove -n ssacli
Removal Result
   Message: The update completed successfully, but the system needs to be rebooted for the changes to be effective.
   Reboot Required: true
   VIBs Installed:
   VIBs Removed: HPE_bootbank_ssacli_4.15.6.0-6.7.0.7535516
   VIBs Skipped:
 
 $ reboot
```

#Check the version information
$esxcli system version get
$esxcli software profile get

#Enter the Maintenance Mode
$vim-cmd hostsvc/maintenance_mode_enter

#Apply the patch using update
$esxcli software sources vib list -d "/vmfs/volumes/datastore1/Patch/VMware-ESXi-7.0U3p-23307199-depot.zip"
$esxcli software vib update --dry-run -d "/vmfs/volumes/datastore1/Patch/VMware-ESXi-7.0U3p-23307199-depot.zip"
$esxcli software vib update -d "/vmfs/volumes/datastore1/Patch/VMware-ESXi-7.0U3p-23307199-depot.zip"

#Reboot & Exit the Maintenance Mode
$reboot
$vim-cmd hostsvc/maintenance_mode_exit