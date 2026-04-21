 LED Blinking using Arduino

 Project Overview :
This project demonstrates a basic Arduino application where an LED blinks at regular intervals.  
It is commonly used as a beginner-level experiment to understand digital output in embedded systems.
Components Required :
- Arduino Board (eg. Arduino Uno)
- LED
- 220Ω Resistor
- Jumper Wires
- Breadboard
 Working Principle :
The LED is connected to digital pin 13 of the Arduino.  
The Arduino sends HIGH and LOW signals to the LED at a fixed interval, causing it to blink.

- HIGH → LED turns ON  
- LOW → LED turns OFF  
- delay(1000) → Waits for 1 second  

 Arduino Code :
 cpp :
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
