Welcome to the Midnite_NMEA wiki!

GPSD

midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo systemctl stop gpsd.socket
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo netstat -apn | grep 2947
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo systemctl disable gpsd.socket
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo gpsd /dev/gps -F /var/run/gpsd.sock
midnite@raspberrypi:~/python_scripts/nmeahp33a $ sudo netstat -apn | grep 2947

