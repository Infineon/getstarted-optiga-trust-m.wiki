# OPTIGA&trade; Trust M Get Started Guide for OPTIGA&trade; Trust IoT Security Development Kit

## Description

This repository contain instructions on how to get started on the above mentioned Developer Kit. The kit comes preflashed and is ready to use. It will connect to AWS IoT with crypto support from OPTIGA&trade; Trust M. We already linked the kit to the Infineon AWS IoT account and a public dashboard is available to show the live data. If you push a button on the board live data is sent from the kit which can be seen on the dashboard.

* You can find more information about the security chip in the core [repository](https://github.com/Infineon/optiga-trust-m)

## Quickstart
* Create a wifi hotspot: **ssid:Infineon**; **passwd:tischtennis**
* Hook up the board to a USB port with the micro usb cable that is shipped with the board. (you should see a blue led).
* Wait for 20 seconds (in case you use your phone for the hotspot your phone will highlight if board is connected)
* Use you phone to scan to QR code on the board to see the live data. (simulated [dashboard](https://d2yrti3q7clpsq.cloudfront.net/) )
* Push the user button (labeled: USR_BTN) that you can find just down left from the QR code.
* If you push the button a few times you will see the button status is reflected in the graph of the dashboard.

## How developer your own MQTT client example with ModusToolbox™
* Follow the steps [here](https://github.com/Infineon/getstarted-optiga-trust-m/wiki/How-to-use-OPTIGA%E2%84%A2-Trust-M-Security-Development-Kit-in-ModusToolbox%E2%84%A2).

## Troubleshooting
In case you run into a problem and no live data can be seen on the dashboard follow the steps below to see where things go wrong.
* Make sure that the wifi hotspot is open (scan with your computer to see the available ssid)
* Make sure there is no typo in the password
* Be sure that the USB port that you use can supply enough power to run the board (try another port)
* If you still run into problems download teraterm and connect to the virtual Com port of the board.
