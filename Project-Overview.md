# 📡 Project Overview

This project implements a **bidirectional proximity-based alert system** using two Raspberry Pi boards connected via a CAN (Controller Area Network) bus. Each node reads proximity values from an APDS9960 sensor over I2C and reacts accordingly using GPIOs and CAN messaging.

---

## 🎯 Objective

- Enable proximity-based interaction between two embedded nodes
- Demonstrate real-time data exchange using **SocketCAN** and **MCP2515**
- Build a state-machine based architecture for reactive LED/motor control
- Emphasize bidirectional communication and sensor redundancy

---

## 🧱 System Components

| Component         | Description                                          |
|------------------|------------------------------------------------------|
| **APDS9960**      | Proximity sensor (I2C)                              |
| **MCP2515**       | CAN controller over SPI                             |
| **SocketCAN**     | Kernel-level CAN stack for Raspberry Pi             |
| **GPIOs**         | LED control on client and server                    |
| **Prox Reader**   | Userspace I2C program writes sensor value to file   |
| **Server Node**   | Sends CAN message if proximity > threshold          |
| **Client Node**   | Turns on LED if server sends alert                  |
|                  | Turns off LED if local proximity > threshold        |

---

## 🧠 High-Level Behavior

1. **Server node**
   - Continuously reads proximity
   - If value exceeds threshold:
     - Sends CAN message to client
     - Waits for client’s ACK (another CAN message)
     - Prints confirmation message when ACK is received

2. **Client node**
   - Waits for CAN message from server
   - Turns ON LED on receiving a proximity alert
   - Reads its own proximity sensor
   - If it detects object again, turns OFF LED and sends ACK

---

## 🔁 State Machines

### Server Node

- **TX State**: Sends proximity if threshold crossed
- **RX State**: Waits for client ACK

### Client Node

- **WAIT_FOR_SERVER**: Receives CAN message
- **CHECK_LOCAL_SENSOR**: Monitors proximity and responds

---

## 💡 Features

- Modular C code using `socket`, `ioctl`, and `fcntl`
- Text-file-based communication for sensor values (`/tmp/proxval.txt`)
- Error-robust CAN frame reading (non-blocking + frame flushing)
- GPIO LED toggling for visual feedback
- Simple bidirectional handshake model

---

## ✅ Status

- ❌ Bidirectional handshake (client-to-server) **not working as expected** due to potential pipe synchronization or CAN reception issues on server side
- ✅ One-way communication confirmed to be **working reliably**
  - Server detects proximity → sends CAN message → client turns ON LED
  - Client detects local proximity → turns OFF LED
- 🎯 Project goal achieved through unidirectional proximity-triggered signaling

---

*Maintained by:* **Parth Varsani**  
*Final Project — ECEN 5713: Advanced Embedded Software Development | CU Boulder*

---

## 📎 More Details

For full code listings and additional breakdown, check the GitHub wiki page:  
👉 [Project Wiki](https://github.com/cu-ecen-aeld/final-project-abhirathkoushik-cub/wiki/Project-Overview)
