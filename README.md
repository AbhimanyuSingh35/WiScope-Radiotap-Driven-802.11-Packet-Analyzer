# 📡 WiScope: Radiotap-Driven 802.11 Packet Analyzer

A **Linux-based low-level Wi-Fi packet analyzer written in C** that captures and decodes raw **802.11 frames** in monitor mode, with **Radiotap-based PHY layer parsing** and **MAC layer analysis**.

---

# 🚀 Features

* 📶 Capture raw Wi-Fi packets using **libpcap**
* 📡 Radiotap parsing (Signal Strength / RSSI)
* 🧠 802.11 MAC frame decoding
* 🔍 Beacon frame detection
* 📊 Device tracking using MAC addresses
* ⚡ Modular pipeline (Capture → Parse → Analyze)

---

# 🏗️ Architecture

```
Raw Packet
   ↓
Radiotap Parser (PHY Layer)
   ↓
802.11 Parser (MAC Layer)
   ↓
Analyzer (Device Tracking + Stats)
```

---

# 📁 Project Structure

```
wifi-sniffer/
│
├── src/
│   ├── main.c
│   ├── capture.c
│   ├── parser.c
│   ├── radiotap.c
│   ├── analyzer.c
│   └── utils.c
│
├── include/
│   ├── capture.h
│   ├── parser.h
│   ├── radiotap.h
│   ├── analyzer.h
│   └── utils.h
│
├── Makefile
└── README.md
```

---

# ⚙️ Installation & Setup

## 1. Install Dependencies

```bash
sudo apt update
sudo apt install libpcap-dev
```

## 2. Build Project

```bash
gcc src/*.c -o sniffer -lpcap
```

## 3. Enable Monitor Mode

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
```

## 4. Run

```bash
sudo ./sniffer wlan0
```

---

# 🧠 Key Concepts Demonstrated

### 🔹 Radiotap Header

* Provides PHY-layer metadata
* Extracted signal strength (RSSI)

### 🔹 802.11 Frame Parsing

* Frame Control decoding using bitfields
* MAC address extraction
* Beacon frame identification

### 🔹 Pointer Arithmetic

* Direct mapping of raw packet buffer to structured headers

### 🔹 Packed Structures

* Ensures byte-accurate parsing of network frames

### 🔹 Device Tracking

* Tracks unique MAC addresses in real-time

---

# 📊 Sample Output

```
===== Frame =====
Signal: -42 dBm
Type: 0 Subtype: 8
SRC: AA:BB:CC:DD:EE:FF | DST: FF:FF:FF:FF:FF:FF | BSSID: AA:BB:CC:DD:EE:FF
[Beacon Frame]
```

---

# 🔥 Advanced Enhancements (Planned)

* Full Radiotap bitmap parsing
* SSID extraction from beacon frames
* Channel utilization analysis
* Real-time CLI dashboard (ncurses)
* Packet filtering engine

---

# 💡 Learning Outcomes

* Deep understanding of **WLAN protocols (802.11)**
* Hands-on experience with **Linux system programming**
* Exposure to **low-level packet processing**
* Practical knowledge of **driver/firmware-level concepts**

---

# 🎯 Use Cases

* Wi-Fi network analysis
* Educational tool for networking students
* Foundation for WLAN driver/firmware development

---

# 🧑‍💻 Author

**Abhimanyu Singh**
Dual Degree (B.Tech + M.Tech), Computer Science

---

# ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!
