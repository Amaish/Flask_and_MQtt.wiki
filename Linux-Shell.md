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


