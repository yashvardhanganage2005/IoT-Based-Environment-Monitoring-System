
# IoT-Based Environment Monitoring System

An ESP32-based IoT project for real-time temperature and humidity monitoring using MQTT and HTTP communication protocols.

## Features
- ESP32-based wireless monitoring
- DHT11/DHT22 sensor integration
- MQTT-based low latency communication
- HTTP REST API support
- Cloud dashboard integration
- Real-time sensor visualization

## Tech Stack
- ESP32
- Arduino IDE
- MQTT Protocol
- HTTP Protocol
- DHT11/DHT22 Sensor
- HiveMQ / Mosquitto Broker
- ThingSpeak / Node-RED Dashboard

## Hardware Requirements
| Component | Quantity |
|-----------|----------|
| ESP32 Dev Board | 1 |
| DHT11/DHT22 Sensor | 1 |
| Breadboard | 1 |
| Jumper Wires | Multiple |
| USB Cable | 1 |

## Circuit Connections

### DHT11 to ESP32
| DHT11 Pin | ESP32 Pin |
|-----------|-----------|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO4 |

## Folder Structure
```
IoT-Based-Environment-Monitoring-System/
├── src/
│   └── environment_monitoring.ino
├── docs/
│   ├── architecture.md
│   └── mqtt_topics.md
├── screenshots/
├── .gitignore
├── LICENSE
└── README.md
```

## Setup Instructions
1. Install Arduino IDE
2. Install ESP32 board package
3. Install required libraries:
   - PubSubClient
   - DHT Sensor Library
   - Adafruit Unified Sensor
4. Update WiFi credentials in code
5. Upload code to ESP32

## MQTT Topics
```
home/environment/temperature
home/environment/humidity
```

## Future Improvements
- Add OLED display
- Add Air Quality Sensor
- Add Telegram alerts
- Deploy custom cloud dashboard

## Author
Yashvardhan Pravin Ganage
