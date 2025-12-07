 Secure Local Encrypted Chat System (Python + Bash Automation)

## Project Overview
This project implements a **secure, encrypted chat system** that runs on a local network.
It includes:

- A **Python server** that accepts multiple clients
- Python clients that send/receive **AES-encrypted messages**
- Logging of all encrypted traffic
- Bash scripts to **monitor logs**, **scan network traffic**, and **simulate DoS attacks**
- Encrypted communication → **Nmap cannot identify service type (expected behavior)**

This system demonstrates:
- Socket programming
- Encryption
- Security automation
- Traffic capture (tcpdump)
- Nmap scanning behaviour on encrypted custom protocols
- Bash scripting for automation

---

## Directory Structure

chat_project/
│
├── server.py
├── client.py
│
├── simulate_attack.sh
├── scan_traffic.sh
├── monitor_logs.sh
│
└── logs/
├── chat.log
└── capture.pcap


---

## ⚙️ Requirements

Ensure these packages are installed:

```bash
dnf install -y python3 python3-pip nmap tcpdump
pip3 install pycryptodome


🚀 Starting the System
1️⃣ Start the Server
python3 server.py


You should see:

[*] Server started on port 5000

2️⃣ Start Each Client

Client 1:

python3 client.py Alice


Client 2:

python3 client.py Bob


Example message:

Alice: hello
Bob received: gH3%$f9... (Encrypted text)

## Network Traffic Scanning (Encrypted Mode)

Run:

./scan_traffic.sh


You will see:

PORT 5000/tcp open  unknown
Service unrecognized...

This is correct and expected, because:

✔ Custom, encrypted protocol
✔ No banners
✔ Not HTTP/FTP/SSH/etc
✔ Nmap cannot fingerprint encrypted custom services

📟 Live Log Monitoring

Show only encrypted messages in real time:

./monitor_logs.sh


Example output:

[+] Real-time monitoring of encrypted messages only
---------------------------------------------------
[Encrypted] O7^%$asd1239dkff==
[Encrypted] 98df09dfDFKDSF==

🔥 Simulate a DoS Attack

Run:

./simulate_attack.sh

You should see:

[!] Launching simulated DoS attack...


Server log will show:

[!] Too many connections - possible DoS attack detected

🛑 Stopping Everything Cleanly

Stop server:

pkill -f server.py


Stop clients:

pkill -f client.py


Stop attack script:

pkill -f simulate_attack.sh


Stop tcpdump or nmap:

pkill tcpdump
pkill nmap


Check if any port 5000 processes are still running:

lsof -i :5000
 

if still running:

kill -9 <PID>

🎤 How to Demonstrate in Presentation
✔ Step 1 — Start server
✔ Step 2 — Start Alice & Bob
✔ Step 3 — Send messages → show encrypted traffic
✔ Step 4 — Open monitor_logs.sh
✔ Step 5 — Run scan_traffic.sh → Show Nmap cannot detect
✔ Step 6 — Run simulate_attack.sh → server detects DoS
✔ Step 7 — Stop all processes cleanly
🧪 Troubleshooting
❗ Nmap hangs too long

Server only accepts encrypted payloads → Nmap does not receive a valid response → multiple probes are sent. Normal.

❗ tcpdump shows 0 packets

Make sure clients are connected and sending messages.

❗ Connection reset

Stop all clients → restart server → reconnect clients.


