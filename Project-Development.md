# Hardware Design
Within this project, I designed three individual components:
* Remote Controlled Robot
* Remote Controller
* Target to Simulate Another Robot

Each component utilized specific parts to accomplish an individual task. Below is a breakdown of the physical makeup of each component.

## Remote Controlled Robot
### Components
* Arduino Uno
* IR Transmitter
* nRF24l01 Transceiver
* H-Bridge Motor Controller
* DC Motors

### Wiring Diagram
![robot_bb](https://user-images.githubusercontent.com/25820879/168178292-f5f62b1a-d182-41b7-b325-00fef929e842.png)

## Remote Controller
### Components
* Arduino Uno
* HiLetgo Arduino Joystick Shield
* nRF24l01 Transceiver
* Replaceable Battery Pack

![61NR1WonMpL _AC_SL1100_](https://user-images.githubusercontent.com/25820879/168178751-79b0a6a3-6bf3-4657-95d6-00a9df6c319e.jpg)

## Target
### Components
* Arduino Uno
* IR Receiver

### Wiring Diagram

![IR_decoder_bb](https://user-images.githubusercontent.com/25820879/168179320-4f71550d-8ec8-4a03-9eaf-3d7ebe9a07d0.png)

# Software Development
In order to develop the project, I had to utilize a series of Arduino libraries. These libraries include:
* SPI.h
* nRF24L01.h
* RF24.h
These libraries are utilized to assist communication using the nRF24l01 module which is used for wireless communication between the controller and the robot. The communication itself uses a data struct that holds the various button and joystick values to present to the robot. The robot then takes this data and actuates based on the values, moving forward, backward, or turning as well as triggering the IR transmitter. This transmitter is intended to send a signal to the target which then blinks the onboard LED when hit. 