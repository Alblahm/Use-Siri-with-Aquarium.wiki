# Hardware necesario <a href="https://github.com/Alblahm/Voice-Controled-Acuarium/wiki/(es)-Hardware-requirements"><img src="https://github.com/Alblahm/Voice-Controled-Acuarium/blob/master/img/Flag_of_Spain.png" align="right" hspace="0" vspace="0" width="35px"></a> <a href="https://github.com/Alblahm/Voice-Controled-Acuarium/wiki/(en)-Hardware-requirements"><img src="https://github.com/Alblahm/Voice-Controled-Acuarium/blob/master/img/Flag_of_Union.png" align="right" hspace="0" vspace="0" width="35px"></a>

* Two led light stripes for the acuarium.
* The water pupmp of the acuarium.
* One Arduino Yun to remotely control everything.
* (Optional, for voice commands) A raspberry pi or a computer with the Hap-Node installed on it.

This repository includes the libraries and sample files that you need to control one or more lights directly from your computer or, if you prefer, from any device that can run the Hap-Node software, like a raspberry pi.

This software is fully compatible with the kodi smart center. It has been tested under a raspberry pi 2 with the OSMC running connected to a Samsung tv. This service does not interferes with the normal behavior of the media center.

This means that, if you already have a raspberry pi with kodi installed on it, then you only have to buy one light and install the software. It uses the Wifi connection to send the commands to the Arduino. 