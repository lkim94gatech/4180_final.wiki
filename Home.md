# Self Parking Car

**Team Members: Joseph Gabel and Leandro Kim**

**Georgia Institute of Technology**

Download Presentation:
[4180 Final Presentation.pptx](https://github.com/lkim94gatech/4180_final/files/15130682/4180.Final.Presentation.pptx)

![Untitledvideo1-ezgif com-video-to-gif-converter](https://github.com/lkim94gatech/4180_final/assets/110474353/030829da-7b3b-4d39-a037-4e18ecf557c6)

## Contents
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

![Flowchart drawio](https://github.com/lkim94gatech/4180_final/assets/110474353/2a46fd35-396e-4932-8714-68b3a8377eb2)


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
Vcc is 3.3v Vdd is 5v
**Schematic:**
![Schematic](https://github.com/lkim94gatech/4180_final/assets/110474353/0dfbd123-26d4-4d14-a240-b89ca98ff8b4)



## Source Code
All source code is included in this repository, as well as various iterations of the code as we developed it. The final project is titled "Self_Parking_Car_FINAL" 

main.cpp
```
#include "mbed.h"
#include "motordriver.h"
#include "ultrasonic.h"
#include "uLCD_4DGL.h"
#include  "Speaker.h"
#include "rtos.h"
#include "PixelArray.h"
#include "WS2812.h"

#define WS2812_BUF 16
#define NUM_COLORS 6
#define NUM_LEDS_PER_COLOR 1


BusOut myled(LED1,LED2,LED3,LED4);
Serial blue(p28,p27);
Motor  left(p21, p22, p23, 1); // pwm, fwd, rev, has brake feature
Motor right(p26, p25, p24, 1);
ultrasonic mu(p6, p7, .1, 1, NULL);
ultrasonic mu1(p12, p13, .1, 1, NULL);
uLCD_4DGL uLCD(p9, p10, p11);
Speaker mySpeaker(p18);
WS2812 ws(p20, WS2812_BUF, 3, 11, 10, 11);
PixelArray px(WS2812_BUF);
void alertDisplay(int distance);

void light_on(){
    for (int j=0; j<WS2812_BUF; j++) {
                    px.SetI(j%WS2812_BUF, 50);
                }
                ws.write(px.getBuf());
}

void light_off(){
    for (int j=0; j<WS2812_BUF; j++) {
                    px.SetI(j%WS2812_BUF, 0);
                }
                ws.write(px.getBuf());
}
void light_color(int color){
    ws.useII(WS2812::PER_PIXEL); 
    for (int i = 0; i < WS2812_BUF; i++) { //change color for loop 
        px.Set(i, color);
    }
}
void rainbow(){
//              LINK TO LIBRARY AND DOCUMENTATION
//-----=====https://os.mbed.com/users/bridadan/code/WS2812/shortlog/=====-----
int colorbuf[NUM_COLORS] = {0x2f0000,0x2f2f00,0x002f00,0x002f2f,0x00002f,0x2f002f}; //different LED colors to rotate through
for (int i = 0; i < WS2812_BUF; i++) {
    px.Set(i, colorbuf[(i / NUM_LEDS_PER_COLOR) % NUM_COLORS]);
}
for (int j=0; j<WS2812_BUF; j++) {
    // px.SetI(pixel position, II value)
    px.SetI(j%WS2812_BUF, 100); //the second value is the brightness 
}
// Now the buffer is written, rotate it
// by writing it out with an increasing offset
for (int z=WS2812_BUF; z >= 0 ; z--) {
    ws.write_offsets(px.getBuf(),z,z,z); 
    wait(0.075);
}

}

void beep(){
    float d = 1;
    mySpeaker.PlayNote(1200.0, d, 0.5);
}

void updateDisplay(int distance) {
    uLCD.cls();
    uLCD.background_color(BLACK);
    uLCD.locate(0, 1);
    uLCD.color(WHITE);
    uLCD.printf("Distance: %d mm   ", distance);
}


void alertDisplay(int distance) {
    uLCD.cls();  // Clear the screen for the alert
    uLCD.background_color(RED);  // Set the background to red
    uLCD.text_width(2);  // Make the text larger
    uLCD.text_height(2);
    uLCD.color(WHITE);
    uLCD.locate(0, 1);
    uLCD.printf("STOP! ");
    uLCD.locate(0, 3);
    uLCD.printf("Dist: %dmm", distance);
}


void checkDistance() {
    mu.startUpdates(); // Start ultrasonic updates
    mu.checkDistance(); // Check for updates
    mu.startUpdates(); // Start ultrasonic updates
    mu.checkDistance(); // Check for updates
    int currentDistance = mu.getCurrentDistance();
    int currentDistance1 = mu1.getCurrentDistance();
    updateDisplay(currentDistance); // Update uLCD display with current distance
}

void stop() {
    left.speed(0.0);
    right.speed(0.0);
    wait(0.5);
}

void park() {
    left.speed(-0.3);
    right.speed(0.3);
    wait(0.7);
}

void park1() {
    left.speed(-0.5);
    right.speed(0.5);
    wait(0.2);
}

void ready() {
    left.speed(0.85);
    right.speed(0.4);
    wait(0.7);
}

void reverse() {
    left.speed(-0.3);
    right.speed(-0.3);
    while(1) {
        //change lcd ui
        checkDistance();
        int distance = mu.getCurrentDistance();
            if (distance > 500) {
            mySpeaker.PlayNote(800.0, 0.1, 0.3);
            light_on();
            mySpeaker.PlayNote(800.0, 0.1, 0.0);
            light_off();
            }
            if(distance > 75 && distance < 500){
                mySpeaker.PlayNote(800.0, 0.025, 0.3);
                light_on();
                mySpeaker.PlayNote(800.0, 0.025, 0.0);
                light_off();
            }
        if (distance < 75) {
            alertDisplay(distance);
            stop();
            break;
        }
    }
    park1();
}


int main()
{
    //LED CODE
    ws.useII(WS2812::PER_PIXEL); 
    for (int i = 0; i < WS2812_BUF; i++) { //change color for loop 
        px.Set(i, 0xff0000);
    }
  
    char bnum=0;
    char bhit=0;

    uLCD.background_color(BLACK);
    uLCD.text_width(2); // Set text width to 2x
    uLCD.text_height(2); // Set text height to 2x
    uLCD.cls(); // Clear the screen

    mu.startUpdates();
    mu1.startUpdates();
    
    while(1) {
        
        checkDistance();
        if (blue.getc()=='!') {
            if (blue.getc()=='B') { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                if (blue.getc()==char(~('!' + 'B' + bnum + bhit))) { //checksum OK?
                    myled = bnum - '0'; //current button number will appear on LEDs
                    switch (bnum) {
                        case '1': //number button 1
                            if (bhit=='1') {
                                left.speed(-0.5);
                                right.speed(-0.5);

                                while(1) {
                                    //change lcd ui
                                    
                                    checkDistance();
                                    int distance = mu.getCurrentDistance();
                                     if (distance > 500) {
                                     mySpeaker.PlayNote(800.0, 0.1, 0.3);
                                     light_on();
                                     mySpeaker.PlayNote(800.0, 0.1, 0.0);
                                     light_off();
                                     }
                                     if(distance > 100 && distance < 500){
                                         mySpeaker.PlayNote(800.0, 0.025, 0.3);
                                         light_on();
                                         mySpeaker.PlayNote(800.0, 0.025, 0.0);
                                         light_off();
                                     }
                                    if (distance < 150) {
                                        alertDisplay(distance);
                                        stop();
                                        park();
                                        light_on();
                                        beep();
                                        break;
                                    }
                                }
                            } else {
                                stop();
                            }
                            break;
                        case '2': //number button 2
                            if (bhit=='1') {
                                park();
                            } else {
                                stop();
                            }
                            break;
                        case '3': //number button 3
                            if (bhit=='1') {
                                left.speed(0.4);
                                right.speed(0.4);

                                while (1) {
                                    checkDistance();
                                    int distance = mu1.getCurrentDistance();
                                    if (distance > 100) {
                                        alertDisplay(distance);
                                        ready();
                                        stop();
                                        reverse();
                                        park1();
                                        break;
                                    }
                                }
                            } else {
                                stop();
                            }
                            break;
                        case '4': //number button 4
                            if (bhit=='1') {
                                //add hit code here
                                rainbow(); 
                            } else {
                                stop();
                            }
                            break;
                        case '5': //button 5 up arrow
                            if (bhit=='1') {
                                left.speed(1.0);
                                right.speed(1.0);
                                wait(0.02);
                                light_off();
                            } else {
                                stop();
                            }
                            break;
                        case '6': //button 6 down arrow
                            if (bhit=='1') {
                                    //change lcd ui
                                checkDistance();
                                int distance = mu.getCurrentDistance();
                                    if (distance > 500) {
                                    mySpeaker.PlayNote(800.0, 0.1, 0.3);
                                    light_on();
                                    mySpeaker.PlayNote(800.0, 0.1, 0.0);
                                    light_off();
                                    }
                                    if(distance > 150 && distance < 500){
                                        mySpeaker.PlayNote(800.0, 0.025, 0.3);
                                        light_on();
                                        mySpeaker.PlayNote(800.0, 0.025, 0.0);
                                        light_off();
                                    }
                                left.speed(-0.5);
                                right.speed(-0.5);
                                wait(0.2);
                                break;
                                } else {
                                stop();
                            }
                            break;
                        case '7': //button 7 left arrow
                            if (bhit=='1') {
                                left.speed(0.5);
                                right.speed(1.0);
                                wait(0.02);
                            } else {
                                stop();
                            }
                            break;
                        case '8': //button 8 right arrow
                            if (bhit=='1') {
                                left.speed(1.0);
                                right.speed(0.5);
                                wait(0.02);
                            } else {
                                stop();
                            }
                            break;
                        default:
                            checkDistance();
                            break;
                    }
                }
            }
        }
        
    }
}
```

## Future Additions

There are many directions you could take this project, however we already have some libraries installed and setup to expand on the existing vehicle. Specifically, the RTOS library had been added for threading which would allow multiple autonomous functions to operate at the same time such as autonomous navigation along with parallel parking. Additionally, installing an 6DoF IMU Breakout - BM1270 could allow the vehicle to have greater accuracy when turning or accelerating and make minor adjustments based on the gyroscopic data. Overall, increasing versatility and enhancing performance.
![22397_1_1](https://github.com/lkim94gatech/4180_final/assets/110474353/925bb9fa-0f6b-4d17-b1d3-6de0ed6d8eb2)