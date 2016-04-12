# The ADS-B Receiver Project wiki :airplane:

## Obtaining And Using This Software

**For new installations...**

    sudo apt-get update
    sudo apt-get install git
    git clone https://github.com/jprochazka/adsb-receiver.git ~/adsb-receiver
    cd ~/adsb-receiver
    chmod +x install.sh
    ./install.sh

**Updating existing installations...**

    cd ~/adsb-receiver
    git fetch --all
    git reset --hard origin/master
    ./install.sh

### Some assembly may still be required...

There is a new web based installer after installing the script.
 Open browser address bar and insert

[IP_ADDRESS_OF_YOUR_DEVICE]/admin/install.php

[Read The Following](https://github.com/jprochazka/adsb-feeder/wiki/Configuring-Dump978) before installing dump978.