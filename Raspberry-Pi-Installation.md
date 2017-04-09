### This was tested on a brand new Raspberry Pi 3 B+

#### Raspberry Pi `uname -a` and `/etc/os-release`
`Linux raspberrypi 4.4.50-v7+ #970 SMP Mon Feb 20 19:18:29 GMT 2017 armv7l GNU/Linux`

```
PRETTY_NAME="Raspbian GNU/Linux 8 (jessie)"
NAME="Raspbian GNU/Linux"
VERSION_ID="8"
VERSION="8 (jessie)"
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```

### Last tested on 4/9/2017

This install took my Pi 3 about 1-1.5 hours to install since there's a lot of compilation involved. Be sure to have a beer handy.

1. `sudo apt-get update; sudo apt-get install git bundler nodejs curl -y`

2. `gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 && curl -sSL https://get.rvm.io | bash -s stable`

3. `source /home/pi/.rvm/scripts/rvm`

4. `rvm requirements`

5. `sudo chmod 777 /opt -R && cd /opt`

6. `git clone https://github.com/scytherswings/Plex-Board.git && cd /opt/Plex-Board`

7. `rvm install 2.3.4 && rvm use 2.3.4@plexdashboard --create`

   This may take a while. It has to compile from source because RaspberryPi is ARM and binaries are compiled and available for x86 etc. Grab a coffee, have a smoke, and then a beer.
Perhaps consider finding a new hobby, like watching paint dry. Artists do that all the time, right?

8. `./serverSetup.sh`

    This step could take a while, especially on older raspis, it has to compile native extensions in C.
It also has to compile the assets and create the database. Put on a tv show or something. 1-2 Beers.

9. `ifconfig`

    I had to set the values in `server_config.yml` to the ip address of my raspi to avoid getting errors about ipv6 binding to 0.0.0.0 etc. This step may be optional depending on the version of raspbian you have installed. The Pi 3  does seem to work OK with the default `server_config.yml` but if you can't open the webpage on `0.0.0.0:3000` then you'll want to edit this file.

10. `./startServer.sh`


#### Here's an imgur album of the install process. The commands are slightly different, I'll remake it again with one command per screenshot.

http://imgur.com/a/junGE