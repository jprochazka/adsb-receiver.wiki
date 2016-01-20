**Please note if you are installing dump978 along with dump1090 on the same device you will need to have a second RTL-SDR device installed on the device.**

# Assigning RTL-SDR Devices

When installing dump978 along with dump1090 using these scripts you will be asked to specify the index or serial number of the device you wish to dedicate to each decoder. This should be done before executing install.sh. _At a later time a mechanism will be added to the scripts to list this information automatically for you. But until a practical solution is found to display this information you will need to look it up manually._

## Get The RTL-SDR Device Indexes

The easiest way I have found to get a list of the indexes and serial numbers for your RTL-SDR devices is to run the command rtl_test.

    rtl_test

More than likely this will error out on you but in the mean time it will display the information you will need within the first few lines of output. For each device the number before the colon is the index. The serial number is the string following the characters SN:. The device index numbers will more than likely be easier to remember and will do the job just fine. The only trick is making sure you associate the device with the correct decoder. Make sure you know which device goes to your 1090MHz antenna and which connects to your 978MHz antenna.

    pi@raspberrypi:~ $ rtl_test
    Found 2 device(s):
      0:  Realtek, RTL2838UHIDIR, SN: 00000001
      1:  Realtek, RTL2838UHIDIR, SN: 00000001

    Using device 0: Generic RTL2832U OEM
    usb_claim_interface error -6
    Failed to open rtlsdr device #0.
    pi@raspberrypi:~ $

Once you have this information you can begin the installation.

## Assigning The RTL-SDR Devices

During the dump978 setup process if dump1090 is present you will be asked to specify which device is to be assigned to which decoder. When asked assign the index or serial number of the RTL-SDR device connected to your 1090MHz antenna as the Dump1090 Dongle. Then assign the index or serial number of the RTL-SDR device connected to your 978MHz antenna as the Dump978 Dongle.

# Enable Loggin (OPTIONAL)

By default dump978 logging is turned off. If you would like to enable logging the scripting is already in place and only needs to be uncommented. In order to do so open the file ~/adsb-feeder/build/dump978//dump978-maint.sh in your favorite text editor. Uncomment all the lines following the line "# Start with logging." up to before the line "# Start without logging." by removing the # in front of the lines. Next comment out all the lines under the line "# Start with logging." by placing #'s in front of each line.

After making the changes it is best to reboot your device in order to make sure the new maintenance script lines are used to execute rtl_sdr to listen for 978MHz signals.