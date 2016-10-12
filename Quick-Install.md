_Understand that the following instructions only give a 10,000 foot overview of the actual setup/upgrade process. If you are not very familiar with this software it is highly recommended that you read through the documentation thoroughly before continuing._

To setup your receiver run one of the following sets of commands and follow the instructions presented to you.

**For new installations...**

    sudo apt-get update
    sudo apt-get install git
    git clone https://github.com/jprochazka/adsb-receiver.git ~/adsb-receiver
    cd ~/adsb-receiver
    chmod +x install.sh
    ./install.sh

_Please note that Raspbian Jessie Lite images are available for download as well._  
_Please refer to the following [page](https://github.com/jprochazka/adsb-receiver/wiki/Using-the-ADS-B-Receiver-Image) for instructions on how to use these images_.

**Updating existing installations...**

_Version 2.4.0 and newer:_

    cd ~/adsb-receiver
    ./install.sh

_Versions released before 2.4.0:_

    cd ~/adsb-receiver
    git fetch --all
    git reset --hard origin/master
    ./install.sh

### Portal setup...

This step pertains to both fresh installations as well as when updating an existing installation. After running the installation scripts you will need to setup the portal by visiting the following web address.

`http://IP_ADDRESS_OF_YOUR_DEVICE/install/`

Supply the information asked for and submit the form once done to complete the setup.