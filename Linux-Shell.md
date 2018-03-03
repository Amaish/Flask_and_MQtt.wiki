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

Install The program `inxi` by typing `sudo apt install inxi` then type `inxi -Fxz` to get the kernel version of your Audio. You should see 

      System:    Host: amaina-Lenovo-ideapad-110-15ISK Kernel: 4.13.0-36-generic x86_64 bits: 64 gcc: 7.2.0
                 Desktop: Gnome 3.26.2 (Gtk 3.22.25-0ubuntu0.1) Distro: Ubuntu 17.10
      Machine:   Device: laptop System: LENOVO product: 80UD v: Lenovo ideapad 110-15ISK serial: N/A
                 Mobo: LENOVO model: Lenovo ideapad 1 v: No DPK serial: N/A
                 UEFI: LENOVO v: 1TCN21WW(V2.02) date: 10/24/2016
      Battery    BAT1: charge: 27.8 Wh 99.9% condition: 27.8/30.1 Wh (93%) model: SANYO PABAS0241231 status: Full
      CPU:       Dual core Intel Core i7-6500U (-HT-MCP-) arch: Skylake rev.3 cache: 4096 KB
                 flags: (lm nx sse sse2 sse3 sse4_1 sse4_2 ssse3 vmx) bmips: 10368
                 clock speeds: max: 3100 MHz 1: 2600 MHz 2: 2600 MHz 3: 2600 MHz 4: 2600 MHz
      Graphics:  Card-1: Intel HD Graphics 520 bus-ID: 00:02.0
                 Card-2: Advanced Micro Devices [AMD/ATI] Sun XT [Radeon HD 8670A/8670M/8690M / R5 M330 / M430]
                 bus-ID: 01:00.0
                 Display Server: x11 (X.Org 1.19.5 ) drivers: modesetting,ati,radeon (unloaded: fbdev,vesa)
                 Resolution: 1366x768@59.97hz, 1920x1080@60.00hz
                 OpenGL: renderer: Mesa DRI Intel HD Graphics 520 (Skylake GT2)
                 version: 4.5 Mesa 17.2.8 Direct Render: Yes
      Audio:     Card Intel Sunrise Point-LP HD Audio bus-ID: 00:1f.3 Sound: ALSA v: k4.13.0-36-generic
      Network:   Card-1: Realtek RTL8101/2/6E PCI Express Fast/Gigabit Ethernet controller
                 driver: r8169 v: 2.3LK-NAPI port: 4000 bus-ID: 02:00.0
                 IF: enp2s0 state: up speed: 100 Mbps duplex: full mac: <filter>
                 Card-2: Intel Dual Band Wireless-AC 3165 Plus Bluetooth driver: iwlwifi bus-ID: 03:00.0
                 IF: wlp3s0 state: up mac: <filter>
      Drives:    HDD Total Size: 1000.2GB (1.3% used)
                 ID-1: /dev/sda model: TOSHIBA_MQ01ABD1 size: 1000.2GB temp: 39C
      Partition: ID-1: / size: 916G used: 12G (2%) fs: ext4 dev: /dev/sda2
      RAID:      No RAID devices: /proc/mdstat, md_mod kernel module present
      Sensors:   System Temperatures: cpu: 51.0C mobo: N/A gpu: 40.0
                 Fan Speeds (in rpm): cpu: N/A
      Info:      Processes: 269 Uptime: 1:22 Memory: 3446.9/7851.0MB Init: systemd runlevel: 5 Gcc sys: 7.2.0
                 Client: Shell (bash 4.4.121) inxi: 2.3.37 

Then type in `dpkg -l | grep linux-image-.*-generic` to get the audio kernel. Then type in `sudo apt-get install --reinstall linux-image-extra-4.13.0-36-generic` to reinstall the kernel. Replace `linux-image-extra-4.13.0-36-generic` with your specific kernel


      sudo apt-get install --reinstall linux-image-extra-4.13.0-25-generic && sudo apt-get install --reinstall 
      linux-image-extra-4.13.0-31-generic && sudo apt-get install --reinstall linux-image-extra-4.13.0-32- 
      generic && sudo apt-get install --reinstall linux-image-extra-4.13.0-36-generic



