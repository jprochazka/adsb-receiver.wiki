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
[Read the Instructions](https://github.com/jprochazka/adsb-feeder/wiki/Configuring-the-Portal#display-temperature-and-range-graphs-using-the-metric-system) on how to change performance graphs to use the metric system.  
[Read the Instructions](https://github.com/jprochazka/adsb-feeder/wiki/Configuring-the-Portal#displaying-the-wlan0-bandwidth-graph) on how to change performance graphs to display WiFi bandwidth usage.