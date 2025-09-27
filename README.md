Light Controlling Sensor Using RFID

Overview
This project demonstrates the use of RFID technology for access control in a lighting system. 
An Arduino board with an MFRC522 RFID module is used to detect authorized RFID tags and control the state of a relay connected to a light bulb or LED. 
It highlights the practical application of RFID in security and automation systems.

Objectives
- Design and implement an RFID-based light control system
- Automate lighting with access control
- Improve energy efficiency and convenience

Features
- RFID authentication using MFRC522 module
- Light control via relay module
- Authorized and unauthorized access detection
- Status indication using LEDs
- Arduino-based implementation

Hardware Components
- Arduino board (Uno/Nano)
- RC522 RFID module
- RFID tags or cards
- Relays
- LEDs
- Breadboard and jumper wires

Working Principle
- The RFID reader detects an RFID card or tag
- Arduino processes the tag ID
- If the ID matches an authorized card, the relay switches the light ON
- Unauthorized cards are denied access and trigger LED indication

Connection Details
- SDA → Pin 10
- SCK → Pin 13
- MOSI → Pin 11
- MISO → Pin 12
- RST → Pin 9
- GND → GND
- 3.3V → 3.3V

Files in this Repository
- Report.pdf : Detailed project report
- Code.ino : Arduino sketch for RFID-based light control
- Presentation.pdf : Slides (if available)
- Diagrams/ : Circuit and schematic diagrams

Future Enhancements
- Add remote monitoring and mobile control
- Expand to multiple devices (fan, AC, appliances)
- Integrate with a smart home automation system
