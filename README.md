# Network Sniffer Dashboard 🔍

A real-time network packet analyzer with a live visual dashboard built using Python and Flask.

## Features
- 📡 Live packet capture using Scapy
- 📊 Real-time protocol distribution chart (TCP/UDP/ICMP/ARP)
- 📈 Packets per second live graph
- 🖥️ Live packet feed table with source/destination IPs
- ⚡ WebSocket-powered real-time updates

## Tech Stack
- Python 3
- Scapy (packet capturing)
- Flask (web server)
- Flask-SocketIO (real-time communication)
- Chart.js (visualizations)

## Installation

### Prerequisites
- Python 3.x
- Npcap (Windows) - https://npcap.com

### Setup
```bash
pip install scapy flask flask-socketio eventlet
```

### Run (as Administrator)
```bash
python app.py
```

Open browser at `http://localhost:5000`

## Project Structure