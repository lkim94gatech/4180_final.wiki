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
* 
*
* 
* 
* Wires, https://www.sparkfun.com/products/124
* 
* 
* 
Non-electronics:
