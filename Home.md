# Background 
In [previous project](https://github.com/healthGamez/firstBikeGame/wiki/stationary-bike-game) a stationary bike exercise game was made. In that project, to read the speed of bike, and Seeduino microprocessor/IO card was used that was soldered to existing magnetic reed-switch of the original bike speed-meter. 

That approach to reading the speed has some disadvantages:
1. First and primary disadvantage is that it requires skill and tools that are not available to most potential targets of the exercise game, i.e. the skills and tools need to solder electronics. 
2. Second, the connection is wired, using USB-serial interface, which is less convenient than a wireless setup, especially as bike has moving parts. 

Thus my next aim is to replace the use of the Seeduino card with an off-the-shelf Bluetooth speed-sensor. 

#Hardware 
The hardware chosen for this project is a [Magne S3+ Speed/Cadence Dual Mode Sensor](https://magenefitness.com/product_s3.html). However as it is based on the BLE (Bluetooth Low Energy) [GATT (Generic Attribute Profile)](https://www.bluetooth.com/bluetooth-resources/intro-to-bluetooth-gap-gatt/) standard, any  BLE GATT Bicycle Speed/Cadence Sensor may be used in same way. 

#So