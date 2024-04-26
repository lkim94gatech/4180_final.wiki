# Self Parking Car

**Team Members: Joseph Gabel and Leandro Kim**

**Georgia Institute of Technology**

Download Presentation

![Untitledvideo1-ezgif com-video-to-gif-converter](https://github.com/lkim94gatech/4180_final/assets/110474353/030829da-7b3b-4d39-a037-4e18ecf557c6)

## Content
* Project Inspiration
* Components
* Schematic
* Main Code
* Future Additions

## Project Inspiration
Earlier in the semester I had seen a commercial by Hyundai for a self parking car. When thinking of ideas for ECE 4180's Spring 2024 Team Design Project, I thought back to that commercial and pondered the feasibility of creating our own autonomous vehicle. 

![73552142470__04330185-5689-4878-88FC-9C897728304D](https://github.com/lkim94gatech/4180_final/assets/110474353/6c3c0cca-10c8-4ac4-be5b-1c9b5d026a6b)

So that's what we set out to do. With the increasing number of autonomous vehicles on the road, creating and developing this project taught a great lesson in accuracy and consistency. There were many challenges whilst building but perhaps the biggest was having the vehicle work in various scenarios and setups. A challenge that is equally as large in the project's real life counterparts. 

We decided to tackle our challenge primarily using distance sensors, placed in very tactical locations. Allowing us to safely backup and park as well as parallel park autonomously, while controlling the vehicle via Bluetooth when not using the autonomous parking mode. The vehicle is controlled by the Bluetooth app which interfaces with the Mbed microcontroller. In manual control mode, the user can use the forward and backward arrow keys to move forward or backward, as well as the left and right arrow keys to rotate left and right respectfully. In autonomous mode, using the 4 digital buttons included in the arrow keys interface, the user can put the vehicle in autonomous reverse park mode, make a perfect right turn, put the vehicle in autonomous parallel park mode, or modify the colors on the LED ring light. A uLCD, speaker, and 16 pixel ring light, convey information to the user and allow for enhanced user interactions. 

## Components
Electronics:
* Mbed LPC1768, https://www.sparkfun.com/products/9564
* uLCD-144G2, https://www.sparkfun.com/products/11377
* Speaker, https://www.sparkfun.com/products/11089
* 2 Ultrasonic Distance Sensors - HC-SR04, https://www.sparkfun.com/products/15569
* Battery Holder to Barrel Jack Connector, https://www.sparkfun.com/products/9835
* DC Barrel Jack Adapter - Female, https://www.sparkfun.com/products/10288
* 2 Hobby Gearmotors - 140 RPM, https://www.sparkfun.com/products/21245
* Mono Audio Amp - TPA2005D1, https://www.sparkfun.com/products/11044
* [16 Bits WS2812B SK6812 5050 RGB LED Ring Lamp](https://www.amazon.com/DIYmall-WS2812-WS2812B-Integrated-Drivers/dp/B0C7CD61WZ/ref=asc_df_B0C7CD61WZ/?tag=hyprod-20&linkCode=df0&hvadid=680659691475&hvpos=&hvnetw=g&hvrand=879256810963144922&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-2259823483582&mcid=69767ae1cde83e5b8f869eb1a111bb1a&gad_source=1&th=1)
* Motor Driver - Dual TB6612FNG, https://www.sparkfun.com/products/14450
* Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy, https://www.adafruit.com/product/2479
* Wall Adapter Power Supply - 5VDC 2A, https://www.sparkfun.com/products/15312
* Breadboard, https://www.sparkfun.com/products/12002
* Wires, https://www.sparkfun.com/products/124

Non-electronics:
* Shadow Chassis, https://www.sparkfun.com/products/13301
* 2 Wheels - 65mm (Rubber Tire, Pair), https://www.sparkfun.com/products/13259
* Bluefruit LE Connect, https://learn.adafruit.com/bluefruit-le-connect/ios-setup
* [Zip ties](https://www.amazon.com/200PCS-Zip-Ties-Strength-Multi-Purpose/dp/B0C9X68BQZ/ref=asc_df_B0C9X68BQZ/?tag=hyprod-20&linkCode=df0&hvadid=693071814205&hvpos=&hvnetw=g&hvrand=8607249836524263173&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010937&hvtargid=pla-2188951489098&psc=1&mcid=b66ebdcaf6e831848a7cb07a54fc5bd1&gad_source=1&gclid=CjwKCAjwoa2xBhACEiwA1sb1BAXhIFEOUNlf1wOY1_Vnsjq4THTlL37-ya84mIW4gFgSUkO63ieE2BoCljsQAvD_BwE) - to mount Ring Lamp
* Wood or plastic as well as adhesive to mount distance sensors

## Schematic

Here are some more images of the vehicle: 
![73552063491__C2576F74-5467-4826-BDD8-F1ED8C48A661](https://github.com/lkim94gatech/4180_final/assets/110474353/3b57cd46-1ccf-45b4-a941-13143881a623)
![IMG_1388](https://github.com/lkim94gatech/4180_final/assets/110474353/9ea7dbd4-74b3-4c44-b61f-f78e26400d1d)
Above is the LED and Speaker circuit that is wired on top of the vehicle
![IMG_1390](https://github.com/lkim94gatech/4180_final/assets/110474353/a29adab5-d98f-4807-9795-47b61cdd9151)
Below the chassis is the rest of the wiring as well as the battery pack 
**Schematic:**



## Source Code
All source code is included in this repository, as well as various iterations of the code as we developed it. The final project is titled "Self_Parking_Car_FINAL" 

