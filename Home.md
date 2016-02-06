# The ADS-B Feeder Project wiki :airplane:

## Obtaining And Using This Software

**For new installations...**

    sudo apt-get install git
    git clone https://github.com/jprochazka/adsb-feeder.git
    cd adsb-feeder
    chmod +x install.sh
    ./install.sh

**Updating existing installations...**

    cd ~/adsb-feeder
    git fetch --all
    git reset --hard origin/master
    ./install.sh

### Some assembly may still be required...

[Read The Following](https://github.com/jprochazka/adsb-feeder/wiki/Configuring-Dump978) before installing dump978.