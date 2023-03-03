
## RTC:
The RPi3 does not have a RTC, but can get time through the network or the GPS. Based on [this post](https://www.lammertbies.nl/comm/info/GPS-time.html), to configure ntpd to set the clock based on gpsd add the following to /etc/ntp.conf:
```
# Read the rough GPS time from device 127.127.28.0
# Read the accurate PPS time from device 127.127.28.1
server 127.127.28.0 minpoll 4 maxpoll 4
fudge 127.127.28.0 time1 0.535 refid GPS
server 127.127.28.1 minpoll 4 maxpoll 4 prefer
fudge 127.127.28.1 refid PPS
```
Note that "fudge" is an actual ntpd command.
