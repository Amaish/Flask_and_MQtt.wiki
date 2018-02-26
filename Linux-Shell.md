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


