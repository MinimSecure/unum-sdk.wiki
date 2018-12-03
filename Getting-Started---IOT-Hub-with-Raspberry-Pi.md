# Getting Started Guide - Raspberry PI and Unum SDK
In this guide we will give instruction to get a Raspberry Pi working as an IOT hub with the Unum SDK and the Minim Labs developer portal. This will give you the ability to see when devices are talking to the internet, monitor them for security vulnerabilities, and in a future release even use schedules and time-limits to limit their activity on the internet.

## Prerequisites
* A Rasberry Pi 3 B+ running the latest version of [Rasbian Stretch](https://www.raspberrypi.org/downloads/raspbian/)
* Register for a [Minim Labs account](https://minim.co/labs)

## Installing Unum-SDK on the Pi

Install dependencies
```bash
# check for updates
sudo apt update

# install dependencies; this may take a few minutes
sudo apt install -y bridge-utils dnsmasq dnsutils gawk hostapd libjansson4
```

Download unum-sdk package from the github release
```bash
curl https://github.com/MinimSecure/unum-sdk/releases/download/v2018.1.0/unum-sdk_2018.1.0_armhf.deb -o unum-sdk.deb
```

Install the unum-sdk
```bash
sudo dpkg -i unum-sdk.deb
```

Configure unum-sdk, for the Raspberry Pi you should pick all of the default values except changing the SSID, Passphrase, and needing the mac address from the Minim Labs Developer Portal.
```bash
minim-config
```

## Troubleshooting
We start a handful of services to make the Raspberry Pi to act as an access point. To view the status for them you can try some of the commands below.
```bash
# The hostapd service is required to actually turn the Pi into an access point
sudo service hostapd status

# The dnsmasq service is used to provide IP addresses to connected devices
sudo service dnsmasq status

# And finally to check the status of the unum-sdk service
sudo service unum status

```

[TODO - location of logs]