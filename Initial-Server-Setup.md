# Prepare Debian
Prepare a standard Raspberry Pi Debian install. If you have used your CM5 before, you may have already configured the boot order on the CM5 and can jump straight into a SSD install. If not, you may need to boot from SD and then migrate your system to an SSD. Again, I won't belabour much here as there are many guides now on how to run 

Otherwise, use an SSD of your choice. Install it in a NVME Enclosure so that you can use the Raspberry Pi Imager `https://www.raspberrypi.com/software/`. Install Debian 64 bit WITHOUT a GUI (ie headless). Ensure that you configure SSH in the additional configuration so that you can access the device on your network. I would STRONGLY recommend against using Wifi here as it will get disabled later on once the RPi Config file is updated. Once you have finished here, put your SSD in the CM5 Carrier Board, ensure that it is connected over ethernet, and boot up.

Once you are set up, log into your server and run `sudo apt update` and `sudo apt upgrade` to make sure you are running the most contemporary versions of everything. We will get to different kernel and firmware versions later on once we have confirmed that the hardware is working correctly.

# Update `config.txt`
Once you have booted in, and are up to date, you can modify your config.txt file. You can copy/paste mine, or you can modify your existing one.

Run `sudo nano /boot/firmware/config.txt` and change your file to resemble the following. Note that this configuration disables the video core, SPI bus, SD card, Wifi and BT modules, as well as sets the base serial baud and DMA control. 

```
# For more options and information see
# http://rptl.io/configtxt
# Some settings may impact device functionality. See link above for details
dtoverlay=disable-wifi-pi5
dtoverlay=disable-bt-pi5
# Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c=on,i2c_baudrate=400000
dtparam=i2s=off
dtparam=spi=off

# Disable SD Card
dtparam=sd=off

# Enable audio (loads snd_bcm2835)
#dtparam=audio=on

# Additional overlays and parameters are documented
# /boot/firmware/overlays/README

# Automatically load overlays for detected cameras
#camera_auto_detect=1

# Automatically load overlays for detected DSI displays
#display_auto_detect=1

# Automatically load initramfs files, if found
auto_initramfs=1

# Enable DRM VC4 V3D driver
#dtoverlay=vc4-kms-v3d
#max_framebuffers=2

# Don't have the firmware create an initial video= setting in cmdline.txt.
# Use the kernel's default instead.
disable_fw_kms_setup=1

# Run in 64-bit mode
arm_64bit=1

# Run as fast as firmware / board allows, and with a constant clock speed
arm_boost=1
force_turbo=1

# Disable compensation for displays with overscan
#disable_overscan=1

#Disable Power and NIC Lights
dtparam=pwr_led_activelow=off
dtparam=pwr_led_trigger=default-on
dtparam=act_led_activelow=off
dtparam=act_led_trigger=none
dtparam=eth_led0=4
dtparam=eth_led1=4

[cm5]
dtoverlay=dwc2,dr_mode=host

[all]
#Enable performance options
usb_max_current_enable=1
dtparam=pciex1=on,pciex1_gen=3

#RTC Module
dtparam=rtc=off
dtoverlay=i2c-rtc,rv3028,addr=0x52,wakeup-source,backup-switchover-mode=3

#GPS Module
dtoverlay=pps-gpio,gpiopin=18,pull=down

#Change Serial Parameters
dtoverlay=uart0-pi5
dtparam=uart0=on,uart0_console=off,uart0_dma=on
#dtoverlay=miniuart-bt #Not necessary since BT is disabled as above
init_uart_baud=460800

#Disable NIC EEE
dtparam=eee=off
```
Once you have changed your config.txt file, save it with `Ctrl + o` and `Ctrl + x` to quit. `sudo reboot` to restart.  