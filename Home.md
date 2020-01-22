Welcome to the Midnite_NMEA wiki!

GPSD

midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo systemctl stop gpsd.socket
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo netstat -apn | grep 2947
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo systemctl disable gpsd.socket
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo gpsd /dev/gps -F /var/run/gpsd.sock
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo netstat -apn | grep 2947

SYSTEMD restart intervals on failure

[Service]
Restart=always
StartLimitInterval=90
StartLimitBurst=3


Enable and Disable overlay

http://wiki.glidernet.org/wiki:prevent-sd-card-corruption