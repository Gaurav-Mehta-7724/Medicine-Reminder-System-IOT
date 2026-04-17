💊 Smart Medicine Reminder System (IoT)

An IoT-based Smart Medicine Reminder System built using ESP8266 (NodeMCU) that helps users take medicines on time with automated alerts, servo-based compartment selection, and real-time countdown display.

📌 Project Overview

This project is designed to assist users in managing their medication schedule efficiently. It uses IoT technology to provide timely alerts, visual countdown, and automated medicine indication.

🔹 Controlled via Blynk IoT Platform
🔹 Uses servo motor to point to medicine
🔹 Provides buzzer alert notification
🔹 Displays countdown on TM1637 display

🚀 Features
⏰ Multi-stage timer system (3 medicine slots)
📱 Remote control using Blynk App
🔔 Buzzer alert for reminders
🔄 Servo motor rotates to indicate medicine
📟 Real-time countdown display
⚡ Non-blocking timer using millis() (efficient)
🛠️ Hardware Components
NodeMCU ESP8266 (WiFi enabled)
Servo Motor (SG90)
Buzzer
TM1637 4-Digit Display
Breadboard
Jumper Wires
USB Cable
💻 Software Requirements
Arduino IDE
Blynk IoT Platform
Libraries:
ESP8266WiFi
BlynkSimpleEsp8266
Servo
TM1637Display
🔌 Circuit Connections
Component	NodeMCU Pin
Servo Signal	D6
Buzzer	D5
TM1637 CLK	D1
TM1637 DIO	D2
📱 Blynk Setup

Create the following datastreams:

Virtual Pin	Function
V1	Timer 1
V2	Timer 2
V3	Timer 3
V4	Start Button
V5	Stop Button

Add widgets:

3 Timer Inputs
Start Button (Switch)
Stop Button
⚙️ Working Process
User sets timer values from Blynk App
Press Start Button
System begins countdown
When timer ends:
🔔 Buzzer beeps
🔄 Servo rotates (60° step)
Process repeats for all stages
After completion:
Servo resets to 0°
System stops
🧠 Logic Used
Uses millis() function instead of delay()
Uses BlynkTimer for non-blocking execution
Multi-stage timer stored in array
Servo rotates step-by-step (0° → 60° → 120° → 180°)
📊 Output
🟢 Initial State
Servo at 0°
Display shows timer
System idle
🔄 During Operation
Countdown decreases
Buzzer activates at completion
Servo rotates
🔴 Final State
After 3 stages completed
Servo resets to 0°
System stops
🎯 Learning Outcomes
Interfacing ESP8266 with multiple devices
IoT system design using Blynk
Real-time timer implementation
Hardware + software synchronization
Debugging and integration skills
📷 Project Images / Demo

(Add your project images or demo video here)

👨‍💻 Author

Gaurav Raj
🎓 MCA (4th Semester)
📘 Internet of Things Lab

📌 Future Improvements
Add mobile notifications
Voice alerts
Medicine tracking history
Mobile app UI enhancement
