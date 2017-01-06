Configure WebCommander
======================
* Download Build Floppy Image (BFI) from http://severinterrier.free.fr/Boot/nu2files/bfi10.zip
* Extract the zip file and copy bfi.exe to webcommander\bfi\
* Create folder flp_image and iso_image under webcommander\bfi\
* Set NFS share on the two folders as illustrated in the screenshot below
![NFS share](https://raw.githubusercontent.com/vmware/webcommander/master/www/images/wiki/nfs.png)
* Put Windows installation ISO images into iso_image

Deploy Windows VM
=================
* Run deployWindowsVmSimple command
![command execution](https://raw.githubusercontent.com/vmware/webcommander/master/www/images/wiki/makevm.png)