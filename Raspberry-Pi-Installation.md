#### This was tested on an old Raspberry Pi B+ model from 2011.
The install took about 4 hours because the raspi 1 is so slow. I don't recommend using the original raspi.

Newer Raspberry PI should take 30-45 minutes.

Last tested on 4/6/2017

1. `sudo apt-get update; sudo apt-get install git bundler nodejs curl -y;`

2. `curl -sSL https://get.rvm.io | bash -s stable`

3. `sudo reboot`

4. `rvm requirements`

5. `sudo chmod 777 /opt -R && cd /opt`

7. `git clone https://github.com/scytherswings/Plex-Board.git`

7. `cd /opt/Plex-Board`

6. `rvm install 2.3.4 && rvm use 2.3.4@plexdashboard --create`
   This may take a while. It has to compile from source because RaspberryPi is ARM and binaries are compiled and available for x86 etc. Grab a coffee, have a smoke, and then a beer.
Perhaps consider finding a new hobby, like watching paint dry. Artists do that all the time, right?

9. `./serverSetup.sh`
This step could take a while, especially on older raspis, it has to compile native extensions in C.
It also has to compile the assets and create the database. Put on a tv show or something. 1-2 Beers.

10. `ifconfig`
    I had to set the values in `server_config.yml` to the ip address of my raspi to avoid getting errors about ipv6 binding to 0.0.0.0 etc.

10 `./startServer.sh`


