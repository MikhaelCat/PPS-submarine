<div align="center">

# 🌊 3D Autonomous Underwater Vehicle (AUV) Simulator

**Physics-based 3D simulation of Autonomous Underwater Vehicles with real-time UDP telemetry streaming and decoupled robotics control API.**

[![Engine](https://img.shields.io/badge/Engine-Unity%203D-black.svg?style=for-the-badge&logo=unity)](https://unity.com/)
[![Language](https://img.shields.io/badge/Language-C%23-239120.svg?style=for-the-badge&logo=c-sharp)](https://docs.microsoft.com/dotnet/csharp/)
[![Protocol](https://img.shields.io/badge/Protocol-UDP%20%7C%20JSON-0078D7.svg?style=for-the-badge)]()
[![Sensors](https://img.shields.io/badge/Sensors-Sonar%20%7C%20MBES%20%7C%20Vision-orange.svg?style=for-the-badge)]()

*Engineered for testing autonomous navigation algorithms, bathymetric mapping, and multi-thruster dynamics without risking physical marine hardware.*

[System Architecture](#-system-architecture) • [Control Protocol](#-control-api-port-8080) • [Sensor Telemetry](#-sensor-telemetry-stream-port-8081) • [Python Quickstart](#-python-integration-quickstart)

---

</div>

## 🌐 System Architecture

The simulation communicates with external autopilots (Python, ROS, C++) through a low-latency, dual-port UDP network model:

```text
  ┌──────────────────────────────────────────────────────────────┐
  │         External Autopilot / Autonomous Controller            │
  │                     (Python / ROS / C++)                     │
  └───────────────┬──────────────────────────────▲───────────────┘
                  │                              │
     Command UDP (Port 8080)        Telemetry Stream (Port 8081)
     [Motor Forces, State Reset]    [MBES, Side-Scan Sonar, IMU]
                  │                              │
                  ▼                              │
  ┌──────────────────────────────────────────────┴───────────────┐
  │                 Unity 3D Marine Simulator                    │
  │     - Multi-Thruster Hydrodynamic Physics Engine             │
  │     - Virtual Multibeam Bathymetric Scanning (MBES)          │
  │     - Side-Scan Sonar Acoustic Reflection Modeling           │
  │     - Onboard Camera Streaming (Base64 JPEG)                 │
  └──────────────────────────────────────────────────────────────┘
```

---

## 🕹️ Control API (Port 8080)

Bidirectional command socket accepting UTF-8 JSON payloads:

### 1. Thruster Force (`set_motor_speed`)
Sets thrust on a specific motor of the designated vehicle:
```json
{
  "request": "set_motor_speed",
  "values": {
    "auv_id": 0,
    "motor_id": 1,
    "force": 0.85
  },
  "request_id": 1001
}
```
* **Parameters:** `auv_id` (int), `motor_id` (1–4), `force` (float from `-1.0` to `1.0`).
* **Response:** `{"status": 0, "request_id": 1001}`

### 2. State Reset (`reset_auv`)
Instantly zeros linear/angular velocities and resets the vehicle to its starting coordinates:
```json
{
  "request": "reset_auv",
  "values": {
    "auv_id": 0
  },
  "request_id": 1002
}
```

---

## 📡 Sensor Telemetry Stream (Port 8081)

The simulator continuously broadcasts telemetry and sensor packets at ~2.5 Hz:

| Packet Type | Description | Key Payload Fields |
| :--- | :--- | :--- |
| **`telemetry`** | State estimation and IMU data | `position: {x,y,z}`, `rotation: {x,y,z}` (Euler), `depth` (float) |
| **`mbes`** | Multibeam Echo Sounder (bathymetric points) | `points_x: [...]`, `points_y: [...]` (seabed contour vectors) |
| **`sonar`** | Side-Scan Sonar (reflection intensity) | `left: [...]`, `right: [...]`, `max_range` |
| **`camera`** | Underwater vision feed | `camera_image`: Base64-encoded JPEG frame |
| **`auv_list`** | Fleet discovery heartbeat (1 Hz) | `ids: [0, 1, ...]` |

---

## 🐍 Python Integration Quickstart

Minimal Python controller for commanding thrusters and logging telemetry:

```python
import socket
import json

# 1. Send motor command
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
command = {
    "request": "set_motor_speed",
    "values": {"auv_id": 0, "motor_id": 1, "force": 0.75},
    "request_id": 1
}
client.sendto(json.dumps(command).encode('utf-8'), ("127.0.0.1", 8080))

# 2. Listen to telemetry broadcast
telemetry_sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
telemetry_sock.bind(("0.0.0.0", 8081))

while True:
    data, _ = telemetry_sock.recvfrom(65535)
    packet = json.loads(data.decode('utf-8'))
    if packet.get("type") == "telemetry":
        print(f"Depth: {packet['depth']}m | Position: {packet['position']}")
```

---

## 📄 License & Attribution

Developed by [MikhaelCat](https://github.com/MikhaelCat) as part of marine robotics engineering research and educational intensives.

**All Rights Reserved — No unauthorized forking, copying, modification, redistribution, or AI/ML training/scraping** without explicit written permission from [MikhaelCat](https://github.com/MikhaelCat). See [`LICENSE`](LICENSE) (including EU DSM Directive Art. 4(3) TDM opt-out).
