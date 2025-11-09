TODO: Add Pictures etc
# BOM
* Raspberry Pi 5 CM5 Lite 16GB RAM (CM5016000) `https://www.digikey.com.au/en/products/detail/raspberry-pi/SC1574/25805561`
* Waveshare CM5 Carrier Board `https://www.waveshare.com/product/raspberry-pi/boards-kits/cm5/cm5-poe-base-a.htm`
* Crucial P310 M.2 2280 1TB SSD (pick whatever you please here)
* (Optional) NVME to USB C Adapter for imaging Debian directly to the SSD rather than to a SD card `https://www.amazon.com.au/Sabrent-Type-C-Tool-Free-Enclosure-EC-SNVE/dp/B08RVC6F9Y/`
* Uputronics GPS HAT `https://store.uputronics.com/products/raspberry-pi-gps-rtc-expansion-board`
* (Optional) Pin to pin jumper cable `https://www.digikey.com.au/en/products/detail/jst-sales-america-inc/AGHGH28K152/6009449`
# CM5 Assembly
The CM5 module is secured to the carrier board according to the directions. It is important to make sure you have an active cooler on the CM5. I used the Waveshare one. I won't recap on this here as there is nothing special to do.

# GPS Module Assembly
The Uputronics HAT is mounted to the 40 Pin GPIO Expansion Header using a 40 Pin stacking header and some standoffs. I need to confirm what length of standoffs I used here, but I trimmed the excess pin-length so that I did not have any chance of bridging pins against the metal enclosure when it is all sealed up. Pin 18 was specifically retained at full length so that I could also attach a pin to pin jumper cable.

Using a 15cm pin to pin jumper cable (make your own or buy some, listed in the BOM) bridge GPIO Pin 18 (Column 2, Row 6 of the Header itself), to the SYNC_OUT pin found on the Carrier Board. It is important here to use the shortest possible length of wire that does not place undue stress on the pins themselves. The CM5 has weak pull-down resistors here, and the impedance of a longer wire than necessary becomes significant.

TODO: Consider an external pulldown resistor on Pin 18; probably a 10k although 22k or 38k will probably work too. 

# (Optional) Modify Carrier Board Case
Drill a hole for the GPS Hat Antenna SMA cable. There is no internal clearance for the Uputronics HAT to fit within the case otherwise. Your choices are to drill out the case to accommodate the SMA port, or to leave the case lid off. Be prepared for bright flashing lights all the time if you opt to leave the case lid off.

Measure the distance from the top left edge of the left-most HDMI port to the centre of the SMA port, both height and width. Use this to mark out on the metal case where the centre-point is for your drill from the edge of the top left of the left-most HDMI port hole (knock a mm off here to accommodate for clearances around the ports themselves). Use an awl to punch a start point, and progressively drill to size.
