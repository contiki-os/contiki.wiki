![Zolertia Z1 mote](http://zolertia.sourceforge.net/wiki/images/4/4f/Z1-B-medium.png)

# Brief

The Z1 mote is equipped with a second generation MSP430F2617 low power microcontroller, which features a powerful 16-bit RISC CPU @16MHz clock speed, built-in clock factory calibration, 8KB RAM and a 92KB Flash memory. Also includes the well known CC2420 transceiver, IEEE 802.15.4 compliant, which operates at 2.4GHz with an effective data rate of 250Kbps. 

Z1 hardware selection guarantees the maximum efficiency and robustness with low energy cost. 

Z1 comes with built-in digital sensors ready to work: a digital programmable accelerometer (ADXL345) and a digital temperature sensor (TMP102) are on the main board.  Many sensors can be connected to the Z1 mote, [Phidgets](www.phidgets.com) are supported out-of-the-box, also I2C sensors can be connected to the Ziglet defacto port, and UART/ADC/SPI communication is available.

The Z1 mote does not require additional HW to program, just an USB cable, also you can use JTAG for programming and debugging.

You can power the Z1 mote with batteries (3.3V) or using 5V from the u-USB port.

## General links of interest:

* [Z1 Official wiki page](http://zolertia.sourceforge.net)
* [Z1 Official online store](http://webshop.zolertia.com)
* [Z1 Datasheet](http://zolertia.sourceforge.net/wiki/images/e/e8/Z1_RevC_Datasheet.pdf)
* [Sensors available for the Z1 mote](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:allsensors)
* [Request specific Z1 support](http://zolertia.com/support)


## Contiki examples and guides:

* [Contiki main page on Zolertia Wiki](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki)
* [Very Brief and basic Contiki walkthrough](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki#Contiki_Walktrough:_learn_Contiki_with_your_Z1_mote)
* [Burn node ID and MAC address to flash](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Change_the_default_MAC_address_and_Node_ID.2C_and_burn_it_to_flash)
* [Quick IPv6/RPL network example](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Create_a_quick_IPv6_network_using_Contiki_and_the_Z1_motes)
* [Z1-enabled IPv6 Webserver](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Create_an_ipv6-based_webserver_with_battery_and_temperature_data)
* [Collect example](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Use_collect_view_to_gather_data_from_your_network)
* [Cooja and MSPSIM examples with the Z1](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Simulate_with_Cooja)
* [How to test Rest/CoAP with the Z1 motes](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Test_REST_example)
* [How to test Rest/HTTP with the Z1 motes](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:Contiki_apps#Test_REST_.28HTTP.29_example)