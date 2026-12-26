<div align="center">

# 🔐 Secure Multi-Room Chat System

### Encrypted chat and file transfer over TCP with SSL/TLS

![Python](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)
![Sockets](https://img.shields.io/badge/Networking-TCP%20Sockets-444444)
![TLS](https://img.shields.io/badge/Security-SSL%2FTLS-2E7D32)
![Threading](https://img.shields.io/badge/Concurrency-Threading-6A1B9A)

[Features](#-features) • [Quick Start](#-quick-start) • [Commands](#-commands) • [Architecture](#️-architecture) • [Performance](#-performance)

</div>

---

## 📌 Overview

A **secure multi-client chat system** built with TCP socket programming and SSL/TLS encryption. Clients on different devices connect over the same **LAN/Wi-Fi network** to chat in rooms, send private messages and share files.

## ✨ Features

| Feature | Description |
|---|---|
| 🔒 **Encrypted communication** | SSL/TLS protects traffic from packet sniffing |
| 👥 **Multi-client support** | Simultaneous connections handled with threading |
| 🌐 **Multi-device connectivity** | Connect from any system using the server's IP |
| 🧠 **Room-based chat** | Predefined rooms: `AI`, `CN`, `ML` |
| 💬 **Private messaging** | Message any user, even in another room |
| 📁 **File transfer** | Chunk-based transfer that works across rooms |
| 📊 **Performance metrics** | Latency, round-trip time (RTT) and throughput |
| 📡 **Active user tracking** | See who is online in each room |
| 🕒 **Timestamps** | Every message is time-stamped |

---

## 🚀 Quick Start

### 1. Start the server

```bash
cd server
python server.py
```

### 2. Find the server's IP address

```bash
ipconfig    # Windows
ifconfig    # Linux / macOS
```

Example: `192.168.0.104`

### 3. Start a client

```bash
cd client
python client.py
```

### 4. Join the chat

```text
Enter server IP: 192.168.0.104
Enter username: Divya13
Choose room: AI
```

> [!NOTE]
> Usernames may contain only letters (`A–Z`, `a–z`), numbers (`0–9`) and underscores (`_`).

---

## 💡 Commands

| Command | Description |
|---|---|
| `<message>` | Broadcast to your current room |
| `/msg <user> <message>` | Send a private message |
| `/sendfile <user> <file>` | Send a file |
| `/users` | View active users |
| `/ping` | Check latency |
| `/exit` | Leave the chat |

### Sample output

**Message**
```text
[18:45:12] Divya13: hello (RTT: 0.53 ms)
```

**`/users`**
```text
Active Users:
AI: Divya13, fatima12
CN: None
ML: None
```

---

## 📂 File Transfer

Create a test file and send it:

```bash
# In your terminal
echo Hello CN Project > test.txt
```

```text
# In the chat client
/sendfile fatima12 test.txt
```

The receiver sees:

```text
Receiving 'test.txt' from Divya13...
Saved as received_test.txt
```

---

## 🏗️ Architecture

```mermaid
flowchart TD
    S["🖥️ SERVER<br/>SSL/TLS · Room management<br/>User tracking · Threading"]
    C1["Client 1<br/>Room: AI"] <-->|TLS| S
    C2["Client 2<br/>Room: AI"] <-->|TLS| S
    C3["Client 3<br/>Room: CN"] <-->|TLS| S
```

### Application protocol

| Message | Purpose |
|---|---|
| `JOIN <username> <room>` | Register and enter a room |
| `/msg <username> <message>\|\|<timestamp>` | Private message |
| `FILE <username> <filename> <size>` | File transfer header |
| `PING` | Latency check |

### Project structure

```text
cn_secure_chat/
├── client/
│   └── client.py
├── server/
│   ├── server.py
│   ├── server.crt
│   └── server.key
├── security/
│   ├── server.crt
│   └── server.key
├── .gitignore
└── README.md
```

### Tech stack

| Component | Technology |
|---|---|
| Language | Python |
| Networking | TCP sockets |
| Security | SSL/TLS (`server.crt`, `server.key`) |
| Concurrency | Threading |
| Version control | Git |

---

## 📊 Performance

| Metric | How it's measured | Observed |
|---|---|---|
| **Latency** | `/ping` command | 5–20 ms (typical LAN) |
| **Response time (RTT)** | Message timestamps | <1–10 ms (LAN) |
| **Throughput** | Data transferred over time, logged by the server | 100–300 KB/s (file transfer) |

**Scalability:** the thread-per-client model suits small to medium loads (10–50 clients). Async I/O would help at larger scale.

---

## 🔧 Fixes and Optimizations

- Fixed file transfer corruption with chunk-based transfer
- Corrected latency calculation and improved RTT precision
- Fixed `/users` command parsing
- Added safe handling of client disconnections
- Improved protocol stability

## 🧠 Learning Outcomes

Socket programming · SSL/TLS security · Multi-client concurrency · Client-server architecture · Protocol design · Performance evaluation
