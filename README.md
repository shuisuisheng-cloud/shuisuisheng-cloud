# Hi, I'm shuisuisheng 

I am a Communication Engineering undergraduate student focusing on **Edge AIoT**, **Embedded Linux**, and **Intelligent Hardware Software Development**.

My current work focuses on building a practical EdgeAIoT system that connects embedded devices, Linux gateways, AI services, and intelligent control agents.

## 🔧 Technical Direction

I am building an EdgeAIoT system with the following layered architecture:

```text
STM32 Device Layer
        ↓
Linux-STM32 IoT Edge Gateway
        ↓
RAG-based Knowledge Service
        ↓
Orange Pi + STM32 Edge AIoT Control System
```

This system covers:

* Sensor data acquisition
* Device status monitoring
* Serial communication and MQTT message forwarding
* RAG-based technical knowledge retrieval
* Agent-based command parsing
* Edge-side intelligent hardware control loop

##  Featured Projects

### 1. STM32 Environment Sensing and Actuator Control Terminal

Device layer of the EdgeAIoT system.

* STM32F411
* FreeRTOS
* OLED multi-page UI
* ESP8266 WiFi communication
* Sensor data acquisition
* Alarm and actuator control
* SNTP time synchronization
* Weather API display

Repository: [stm32-smartdesk-freertos](https://github.com/shuisuisheng-cloud/stm32-smartdesk-freertos)

---

### 2. Linux-STM32 IoT Edge Gateway

Communication layer of the EdgeAIoT system.

* Linux serial communication
* UART protocol parsing
* MQTT message forwarding
* Multi-threaded data processing
* JSON device data format
* Logging and reconnect mechanism
* Device command downlink

Repository: [mqtt-iot-gateway](https://github.com/shuisuisheng-cloud/mqtt-iot-gateway)

---

### 3. RAG-based Personal Technical Knowledge Service

Knowledge layer for the edge AI Agent.

* FastAPI
* ChromaDB
* Ollama
* Document parsing
* Text chunking and vector retrieval
* RAG question answering
* Source-traceable answers
* REST API for Agent integration

Repository: [rag-knowledge-service](https://github.com/shuisuisheng-cloud/rag-knowledge-service)

---

### 4. Orange Pi + STM32 Edge AIoT Control System

Agent control layer of the EdgeAIoT system.

* Orange Pi as edge computing node
* STM32 device terminal integration
* MQTT-based device control
* Whisper speech recognition
* LLM / Agent command parsing
* RAG-based context retrieval
* Web or REST API device status display
* Smart scene control

Repository: [orange-pi-stm32-edge-aiot](https://github.com/shuisuisheng-cloud/orange-pi-stm32-edge-aiot)

##  Tech Stack

### Languages

* C
* Python
* C++ basics / STL
* Verilog
* MATLAB

### Embedded & RTOS

* STM32F1 / STM32F4
* FreeRTOS
* GPIO / UART / I2C / SPI / ADC / PWM / DMA
* OLED
* ESP8266
* Sensor acquisition
* Actuator control

### Linux & AIoT

* Linux
* Shell
* Git / GitHub
* Serial communication
* Socket
* Multi-threading
* MQTT
* JSON
* REST API
* Logging and reconnect mechanism

### Edge AI & Intelligent Applications

* Whisper
* Ollama
* FastAPI
* RAG
* ChromaDB
* Agent tool calling
* Edge device state perception and control loop

### Tools

* VSCode
* Keil MDK
* STM32CubeMX
* MATLAB
* Overleaf

##  Learning Notes

I also maintain algorithm and engineering notes:

* LeetCode practice mainly in Python
* STM32 module understanding notes
* Linux gateway development notes
* RAG and Agent development notes
* EdgeAIoT project logs

Repository: [leetcode](https://github.com/shuisuisheng-cloud/leetcode)

##  Goal

My goal is to become an engineer who can build practical **Edge AIoT systems**, combining embedded devices, Linux gateways, AI services, and intelligent hardware control.
