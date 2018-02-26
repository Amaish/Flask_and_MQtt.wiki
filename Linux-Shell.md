To remove any the linux-extra and linux-extra-image files, which are problematic and old.

For each package:

`sudo mv /var/lib/dpkg/info/<PACKAGE-NAME>.* /tmp/`

Then:

`sudo apt-get autoremove && sudo apt-get autoclean`

Then install/update the latest linux image file

`sudo apt-get install linux-generic`