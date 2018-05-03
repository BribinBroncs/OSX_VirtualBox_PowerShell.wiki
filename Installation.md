Welcome to the OSX_VirtualBox_PowerShell wiki!

Firstly ensure VirtualBox is not running

Run the script it should look like below don't know why the disk creation has errors but it seems to work ok for me regardless.
![](https://i.imgur.com/ohHOUqB.png)

Start the disk utility when OSX Boots
![](https://i.imgur.com/bb1iwuG.png)

Erase the disk that was created
![](https://i.imgur.com/iO7vJ4s.png)

Name the disk something
![](https://i.imgur.com/WD9nluo.png)

Close the disk utility to go back to the main menu and select "Reinstall macOS"
![](https://i.imgur.com/QQ3rpoG.png)

Click "Continue"
![](https://i.imgur.com/BhjmU2i.png)

Click "Agree"
![](https://i.imgur.com/tenAGWO.png)

Select the drive that was erased
![](https://i.imgur.com/1XH2z54.png)

Wait for installation to finish
![](https://i.imgur.com/Ng6wmED.png)

After this has completed the VM will reboot and then boot straight back into the Initial installation menu we started with so we need to power off the VM. 
![](https://i.imgur.com/NDfmZfi.png)

Download the Clover Bootloader ISO from here
[Clover Boot Loader ISO](https://sourceforge.net/projects/cloverefiboot/files/Bootable_ISO/CloverISO-4449.tar.lzma/download)

Select the settings of the VM and remove the installation disk
![](https://i.imgur.com/6xJSuG8.png)

Attach the Clover ISO
![](https://i.imgur.com/KLJfvwY.png)

Select System Properties and ensure that "Optical" is selected. . Click OK then Power on the virtual machine
![](https://i.imgur.com/EJg7zFo.png)

Select the install disk at the Clover Boot loader screen
![](https://i.imgur.com/paKtRIc.png)

Wait for the VM to boot
![](https://i.imgur.com/UeD1aYT.png)

Install should resume
![](https://i.imgur.com/GucgrXb.png)

OSX will attempt to restart
![](https://i.imgur.com/lCvnXG1.png)

Reboot didn't work for me so I just power it off here
![](https://i.imgur.com/uVyD51w.png)

![](https://i.imgur.com/0W4QwiL.png)

Go into the VM Settings and remove the Optical drive ISO (Clover) it shouldn't be needed anymore
![](https://i.imgur.com/zOkIVCI.png)

Power back on the VM and you should see the final configuration screen if it all went well. 
![](blob:https://imgur.com/99f60ddd-b0d1-4a7e-9c12-2f46c8844863)
