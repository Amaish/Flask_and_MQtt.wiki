To remove any the linux-extra and linux-extra-image files, which are problematic and old.

For each package:

`sudo mv /var/lib/dpkg/info/<PACKAGE-NAME>.* /tmp/`

Then:

`sudo apt-get autoremove && sudo apt-get autoclean`

Then install/update the latest linux image file

`sudo apt-get install linux-generic`

# Mariadb Installation

      sudo apt-get install software-properties-common
      sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
      sudo add-apt-repository 'deb [arch=amd64,i386] http://www.ftp.saix.net/DB/mariadb/repo/10.2/ubuntu artful main'

To generate the repo click [here](https://downloads.mariadb.org/mariadb/repositories/#mirror=telkom&distro=Ubuntu&distro_release=artful--ubuntu_artful&version=10.2)

After that run the following commands:

      sudo apt update
      sudo apt install mariadb-server

Mariadb uninstallation:

These are a few options which might be useful when uninstalling mariadb:
The command below will remove just the mariadb-server package itself.

`sudo apt-get remove mariadb-server`

This will remove the mariadb-server package and any other dependant packages which are no longer needed.

`sudo apt-get remove --auto-remove mariadb-server`

If you also want to delete your local/config files for mariadb-server then this will work, but be careful with this one.

`sudo apt-get purge --auto-remove mariadb-server`

If you want to remove the repository, locate it by using commands such as 

`locate lists`

Then type in the command below: 
`sudo mv /var/lib/apt/lists/www.ftp.saix.net_DB_mariadb_repo_10.1_ubuntu_dists_xenial_main_binary-amd64_Packages /tmp/`

replace `/var/lib/apt/lists/www.ftp.saix.net_DB_mariadb_repo_10.1_ubuntu_dists_xenial_main_binary-amd64_Packages` with your repository. This moves the repository to a temporary folder which you can now clean from the system using

`sudo apt-get autoremove && sudo apt-get autoclean`

## Hardware issues Drivers

Go to terminal Next type in `sudo apt install hwinfo` After its installed type in `hwinfo --sound` Find `Hardware Class:Sound` When you find it check if the driver is active Finally use `modprone` command in my computer is `modprobe snd_hda_intel` The `hwinfo --sound` should look like this:

      07: PCI 1f.3: 0403 Audio device                                 
        [Created at pci.378]
        Unique ID: nS1_.G2BhO_wGag4
        SysFS ID: /devices/pci0000:00/0000:00:1f.3
        SysFS BusID: 0000:00:1f.3
        Hardware Class: sound
        Model: "Intel Sunrise Point-LP HD Audio"
        Vendor: pci 0x8086 "Intel Corporation"
        Device: pci 0x9d70 "Sunrise Point-LP HD Audio"
        SubVendor: pci 0x17aa "Lenovo"
        SubDevice: pci 0x3818 
        Revision: 0x21
        Memory Range: 0xa3420000-0xa3423fff (rw,non-prefetchable)
        Memory Range: 0xa3410000-0xa341ffff (rw,non-prefetchable)
        IRQ: 16 (no events)
        Module Alias: "pci:v00008086d00009D70sv000017AAsd00003818bc04sc03i00"
        Driver Info #0:
          Driver Status: snd_soc_skl is active
          Driver Activation Cmd: "modprobe snd_soc_skl"
        Driver Info #1:
          Driver Status: snd_hda_intel is not active
          Driver Activation Cmd: "modprobe snd_hda_intel"
        Config Status: cfg=new, avail=yes, need=no, active=unknown

If you get `modprobe: ERROR: could not insert 'snd_hda_intel': Unknown symbol in module, or unknown parameter (see dmesg)` 

Try out the following `lspci -nnk | grep -i -A7 audio` followed by `lsmod | grep snd` followed by `dmesg | grep -iC 3 snd`





