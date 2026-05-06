
# System Architecture

## Workflow
1. Sensor collects temperature and humidity
2. ESP32 processes sensor readings
3. MQTT publishes data to broker
4. Dashboard subscribes to MQTT topics
5. Users monitor data in real-time

## Communication Protocols
- MQTT for low latency messaging
- HTTP for API integration

## Cloud Integration
Supported platforms:
- Node-RED
- ThingSpeak
- Blynk
- AWS IoT Core
