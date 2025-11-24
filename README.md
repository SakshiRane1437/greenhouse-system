# greenhouse-system
 
## Project Overview
This project focuses on building an IoT-based smart greenhouse monitoring system that tracks key environmental parameters such as temperature, humidity, soil moisture, and light intensity. All data is displayed on a web dashboard, and the system can automatically control devices like fans, pumps, and lights when required.

## Workflow Steps:
Sensors collect real-time data
ESP8266 sends data to backend
Data is stored in MongoDB
User views live data on web dashboard (React.js)
If threshold is reached → system auto turns ON/OFF devices (fan/pump/light)

# Technologies Used
Layer	Technology
Microcontroller	ESP8266 (Arduino IDE - C++)
Sensors	DHT11, Soil Sensor, LDR
Frontend	React.js
Backend	Node.js + Express
Database	MongoDB
Others	Relays for control, LCD display

# Application
Smart farming
Agricultural research labs
Greenhouse automation
University projects
Sustainability studies
