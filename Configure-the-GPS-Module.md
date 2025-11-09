There are several ways to configure the UBlox-M8 module found on the Uputronics GPS HAT. I will review a few methods that I have used including the `ubxtool`, direct access to the M8 over the on-HAT USB-C serial port, as well as `ser2net` to allow the UBlox u-center access over the network. I do not use Windows, and so my experience with u-center is entirely based on running a Windows VM on my Mac.

# Setup GPSD
The GPSD daemon creates a userland GPS device that integrates the serial data out and the PPS timing. Note that the HAT has a default baud rate out of the box of 115200bps, and supports up to 460800bps according to the data sheet. We will need to change the settings on the M8 chip to eventually bump up the baud rate as this will reduce buffer overruns and timestamp lag.

## Edit the GPSD systemd unit file
Edit the following, save and exit: `sudo nano /lib/systemd/system/gpsd.service`

```
[Unit]
Description=GPS (Global Positioning System) Daemon
Documentation=man:gpsd
Requires=gpsd.socket
# Needed with chrony SOCK refclock
After=setserial.service
After=chronyd.service

[Service]
Type=forking
# Uncomment the following 3 lines once you have a RT Kernel installed
#CPUSchedulingPolicy=rr
#CPUSchedulingPriority=20
#CPUAffinity=3
EnvironmentFile=-/etc/default/gpsd
ExecStart=/usr/sbin/gpsd $GPSD_OPTIONS $OPTIONS $DEVICES

[Install]
WantedBy=multi-user.target
Also=gpsd.socket
```



# Setup Device Tree GPS
TODO: Write a DTS file that creates a Kernel Mode GPS device integrating the PPS signal and serial data. This should see better latency from a RT Kernel standpoint. The kernel supports it ... just needs to be written.