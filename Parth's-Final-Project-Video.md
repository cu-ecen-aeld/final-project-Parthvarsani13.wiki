# 🎥 Video Link  
📽️ *[Upload to Google Drive / YouTube and paste your link here]*

---

## 📝 Project Overview  
This project implements a **bidirectional CAN-based proximity alert system** using Raspberry Pi and APDS9960 sensors. Two Raspberry Pi nodes communicate using SocketCAN (via MCP2515), making real-time decisions based on both local and remote proximity readings.

The system demonstrates embedded communication, GPIO control, I2C sensor interfacing, and state machine design.

---

## 🧠 System Design Overview  
- **Platform:** Raspberry Pi (Yocto-built Linux)
- **Sensor:** APDS9960 proximity sensor via I2C
- **Communication:** SocketCAN over MCP2515 CAN modules
- **Nodes:**
  - **Server Node:**
    - Continuously reads its local APDS9960 sensor
    - Sends CAN message to client if proximity > threshold
    - Waits for client ACK and prints confirmation
  - **Client Node:**
    - Waits for CAN message from server
    - Turns ON GPIO LED if remote proximity > threshold
    - Monitors local proximity sensor
    - Turns OFF LED if own proximity > threshold and ACKs back to server

All logic is implemented in C using a state machine approach.

---

## 🔧 Key Components  
- `/tmp/proxval.txt`: Shared file for proximity data from I2C reader  
- `/dev/pinet`: Optional character device used for ioctl-based data exchange  
- **`prox_reader.c`**: Userspace I2C driver writes proximity values to file  
- **`rx_client.c`**: Client state machine CAN receiver and GPIO controller  
- **`tx_server.c`**: Server state machine CAN transmitter and LED controller  

---

## ⚠️ Challenges Faced  
- Handling stale CAN frames when transitioning between TX and RX states  
- Ensuring synchronized transitions in a distributed embedded system  
- Filtering false positives/negatives from APDS9960 proximity noise  
- Debugging non-blocking SocketCAN reads and validating ACK reliability  

---

## 🧠 Lessons Learned  
- Developed robust state-machine logic for embedded interaction  
- Gained experience with SocketCAN, GPIO, I2C, and inter-process communication  
- Understood synchronization issues between distributed embedded nodes  
- Learned how to design for feedback, retries, and noise filtering in real-time systems

---

## 📁 File Structure  
