**PS - The Documentation is not complete, I will add the necessary steps regurlarly, but at the moment I am styding so the time is unfortunately limited**

The SCCM installation and configuration is a long process where you need to create some items before its possible to have the process automated

1.  Create a VHD disk. We need to have the disk to save all the installation files.<br />
The disk needs to at least 12GB, format mount the disk, format and name the volume to **sccmusb**.

```Powershell
$VolumeName = "sccmusb"
$VHDPath = "C:\sccmusb.vhdx"
New-VHD -Path $VHDPath -SizeBytes "12GB" -Dynamic 
Mount-VHD -Path $vhdPath
$Disk = Get-Vhd -Path $VHDPath
Initialize-Disk $Disk.DiskNumber
$Partition = New-Partition -AssignDriveLetter -UseMaximumSize -DiskNumber $disk.DiskNumber
Format-Volume -FileSystem NTFS -Confirm:$false -Force -Partition $Partition -NewFileSystemLabel $VolumeName
Dismount-VHD -Path $VHDPath
```
2. Lanuch the sccm self extract .exe file and chose your VHD disk as the destination

3. Mount the SQLServer2019 ISO file, copy all the files and save the files in your VHD\server2019 folder

4. Run the ADK setup, select to download the files, Copy the folder where you saved your files to VHD disk