# SpiceVM 1.0 BETA
### This is first release of Spice Virtual Machines. Simply BETA Server.
## SpiceVM 1.2.0 Public Release
### Changes:
### 1. We are again back to cvm 2.0 but it is more stable at termux!
### 2. No more slow VMs! Hosting on VMWare or VBox(VBox on my 2nd laptop).
### 3. The server is FOR NOW released for public usage! It is first offical release.
### 4. The FreeVPS are on SpiceVM for now. We are hosting it using anydesk and passwords.
### Fixes:
### 1. Fixed crashing at more VMs.
### 2.Fixed bans option.
### Also we are using now real SpiceNET on our VMs
## SpiceVM 1.2.1 little update but not that little!
### Changes:
### 1. We are now on cvm 1.2.x instead of 2.0!
### 2. New hosting! Ubuntu 21.04 with KVM support!
### Have great time on Spice Virtual Machines!
## SpiceVM 3.1.0 Developer Preview 1 has been released!
# We got real kernel! Now i need copy kernel to host and power on server. This is offical Developer Preview 2! Also big thanks for Happy enderman and Slara for making kernel. 
Some updates from previous versions:
Both server and Services
-added kernel: a "manager" of whole servers
-more stable servers
-better security
Server:
-more stable servers
-admins/mods have their accounts
-hosting in cvm 2.0
-non-admin vms accs
-added special log module and cvm logging
Services:
-special logging module from Kernel
-added Account System: you need type your username and password to access your VM (login window is showed under ManagerVM)
-using tmoe's kernel settings, custom VM kernel: for now (idk why i cant change) SLARA-KERNEL, im gonna change it soon
-non-sudo accounts: no more sudo accounts due to many firmware (Operating System/ROM/container) destructions and some modules have access to host/ManagerVM
-ability to get into ManagerVM: you need break firmware and while bootloader is trying to load VM, it crashes and loads ManagerVM desktop (inspired by my yoga yab 2 tablet and killing andorid to get into uefi cuz droidboot is dead)
-AVDs have been disabled due to Kernel isnt supported for now
-and one more thing: u can noclip out of SpiceVM-Services/SpiceVM to backrooms if u broke firmware and did something in ManagerVM, added to improove security ;)

The Android 13 Beta tests has started! We are closer to get KVM ;)
### Added AVD (info in wiki page "Android Virtual Devices" and improvements to SVM
### We're still trying to "build" kernel, it manages whole SpiceVM (SpiceVM Kernel page)
## SpiceVM 1.3.0 Biggest update! (codename SVMxmas)
### Changes:
### 1. Changing server name to SpiceVM XMas.
### 2. Added support for rdp(1024x768 resolution).
### 3. Hosting on vbox rdp for sound(at ubuntu 18.04 vmware with vt-x support).
### 4. Using full virtualized network service-SpiceNET.
### 5. Our VMs have now aero support!
### 6. You can use the service evenon TV! Still trying to add take turn button.
### 7. In some days we will get new host that uses qemu(it's even faster than my pc).
### 8. Hosting at collab-vm 1.x
### New VMs:
### 1. Windows7 x86
### 2. Windows XP
### 3. Ubuntu PRoot 18.04
### 4. Windows Aero8 x86
### 5. VirusFarmVM Vista

## SpiceVM future updates notify:
SVM brings up KVM! SVM x KVM available soon!
### That version apply for whole Spice Virtual Machines
### As google adds pKVM into android 13 we'll be able to use KVM in our VMs!
### My device (xiaomi poco f3) is first in compatibile devices xiaomi so check announcements here and our github wiki for more info
### KVM can run win11 arm64 natively in android 13 too, booted up in 20 secs! It runs real linux arm64 (not proot) booted up in 10 secs, really fast! As its really big feature to virtualization geeks so in SVM it's big update too: SVM 3.1.0 will be released after i get android 13 on my phone!
# If u have compatibile device and want host vm to server, u can as always host it, just i need vnc portforwaded :)
## VM host specs:
### 8 gb LPDDR5 RAM 
### 256 gb ROM storage
### CPU: Snapdragon 870 3.20 ghz

## WARNING: If u want to use KVM and want x86 vm its NOT POSSIBLE due to host (poco f3) is arm64 device.

### Another improvents to SVM 2.0.0:
Added RDP support for VMs to get sound (vbox supported too)