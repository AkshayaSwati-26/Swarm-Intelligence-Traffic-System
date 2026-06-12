# 🚦 Swarm Intelligence-Based Smart Traffic Management for Indian Cities

### Adaptive Edge AI + MQTT Swarm Coordination for Real-Time Traffic Optimization

> A decentralized intelligent traffic management system that evolves from fixed-time signals to rule-based control, Edge AI inference, and MQTT-powered swarm coordination for adaptive traffic optimization and emergency vehicle prioritization.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![SUMO](https://img.shields.io/badge/SUMO-Traffic%20Simulation-green)
![ONNX](https://img.shields.io/badge/ONNX-Edge%20Inference-orange)
![MQTT](https://img.shields.io/badge/MQTT-Swarm%20Coordination-purple)
![KPIT Sparkle](https://img.shields.io/badge/KPIT%20Sparkle-National%20Finalist-red)

---

## 📌 Problem Statement

Urban traffic systems in many Indian cities still operate using fixed-time traffic signals.

These systems:

* Do not adapt to real-time traffic conditions
* Cause unnecessary congestion and vehicle delays
* Increase fuel consumption and emissions
* Delay emergency vehicles at intersections
* Lack coordination between neighboring junctions

The result is inefficient traffic flow and poor utilization of existing infrastructure.

---

## 💡 Our Solution

We propose a **Swarm Intelligence-Based Smart Traffic Management System** where each intersection acts as an autonomous intelligent agent.

The system:

✅ Analyzes traffic conditions locally using Edge AI

✅ Dynamically adjusts signal phases in real time

✅ Communicates with neighboring intersections through MQTT

✅ Creates emergency green corridors automatically

✅ Scales from a single junction to city-wide deployment

---

# 🏗 Development Journey

The project was developed in three progressive stages.

---

## Phase 1 — Baseline Fixed-Timer System

### Objective

Establish a benchmark traffic control strategy.

### Characteristics

* Fixed signal timing
* No traffic awareness
* No adaptation
* No inter-junction communication

### File

```bash
baseline_system.py
```

This acts as the reference system for all comparisons.

---

## Phase 2 — Edge AI Adaptive Controller

### Objective

Replace rigid rule-based logic with intelligent traffic control.

### Workflow

Traffic State →
Neural Network →
Signal Decision →
Adaptive Phase Timing

### Model Inputs

| Feature        | Count |
| -------------- | ----- |
| Queue Length   | 4     |
| Average Speed  | 4     |
| Emergency Flag | 1     |

Total Inputs = **9**

### Neural Network

* Feed Forward Neural Network
* Hidden Layer: 64 Neurons
* ReLU Activation
* Edge Optimized

### Inference Performance

```text
< 20 ms
```

### Deployment

Model exported to:

```bash
traffic_model.onnx
```

using ONNX Runtime for lightweight edge execution.

---

## Phase 3 — MQTT Swarm Coordination

### Objective

Enable decentralized coordination between intersections.

### Communication Architecture

```text
Junction A
     ↓
MQTT Broker
     ↓
Junction B
```

Each intersection:

Publishes:

* Congestion State
* Queue Length
* Emergency Vehicle Flag

Subscribes:

* Neighboring Junction State

This creates a self-organizing swarm capable of network-level traffic optimization.

---

# 🏛 System Architecture

```text
                Cloud Analytics Layer
                         │
                         ▼
              Performance Dashboard
                         │
                         ▼
                 MQTT Broker Layer
          (Swarm Coordination Engine)
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼

   Junction A       Junction B       Junction C

       │                 │                 │

       ▼                 ▼                 ▼

 Edge AI Node      Edge AI Node      Edge AI Node

       │                 │                 │

       ▼                 ▼                 ▼

 SUMO Sensors      SUMO Sensors      SUMO Sensors
```

---

# 🔄 System Workflow

```text
Traffic Sensors
        ↓
Traffic State Extraction
        ↓
Edge AI Inference
        ↓
Signal Phase Decision
        ↓
MQTT State Sharing
        ↓
Swarm Coordination
        ↓
Traffic Optimization
        ↓
Analytics Dashboard
```

---

# ⚙️ Technology Stack

| Layer              | Technology          |
| ------------------ | ------------------- |
| Traffic Simulation | SUMO                |
| AI Model           | PyTorch             |
| Edge Deployment    | ONNX Runtime        |
| Coordination       | MQTT (Mosquitto)    |
| Communication      | Publish / Subscribe |
| Data Processing    | Python              |
| Dashboard          | Streamlit / Flask   |
| Analytics          | Pandas + Plotly     |

---

# 📊 Simulation Results

Comparison between Fixed-Timer and Swarm AI Controller.

| Metric           | Fixed Signal | Swarm AI   | Improvement |
| ---------------- | ------------ | ---------- | ----------- |
| Average Delay    | 98.7 sec     | 87.6 sec   | 11%         |
| Max Queue Length | 124          | 116        | 6%          |
| Throughput       | 118 veh/hr   | 200 veh/hr | 69%         |
| Stalled Vehicles | 10           | 0          | 70%         |
| AI Response Time | N/A          | <20 ms     | Real-Time   |

---

# 🚑 Emergency Vehicle Priority

The system continuously monitors emergency vehicle presence.

When detected:

1. Emergency flag is raised
2. MQTT broadcasts priority state
3. Neighboring intersections coordinate
4. Green corridor is created automatically

Result:

* Faster ambulance movement
* Reduced emergency response delay
* Improved public safety

---

# 📈 Analytics Dashboard

The dashboard provides:

### Live Monitoring

* Queue Length
* Waiting Time
* Throughput
* Congestion Score
* Emergency Events

### Comparative Analysis

* Baseline vs Rule-Based
* Rule-Based vs Edge AI
* Edge AI vs Swarm AI

### KPIs

* Delay Reduction
* Queue Reduction
* Throughput Gain
* Emergency Clearance Performance

---

# 📂 Project Structure

```bash
Swarm-Intelligence-Traffic-System/
│
├── baseline_system.py        # Fixed-timer baseline controller
├── adaptive_signal.py        # Edge AI signal controller
├── adaptive_signal_mqtt.py   # MQTT-enabled swarm controller
├── adaptive_system.py        # AI + MQTT integrated system
├── mqtt_dashboard.py         # Real-time monitoring dashboard
├── train_model.py            # Neural network training
├── export_to_onnx.py         # ONNX model export
├── data_logger.py            # Simulation data logging
├── comparison.py             # Performance comparison
├── app.py                    # Main application
│
├── traffic_model.onnx        # Edge AI model
├── traffic_model.pth         # Trained model weights
├── traffic_scaler.pkl        # Input scaler
│
├── kpit.sumocfg              # SUMO configuration
├── kpit.net.xml              # Traffic network
├── road.net.net.xml          # Road network
│
├── traffic_training_data.csv # Training dataset
├── comparison_results.csv    # Benchmark results
│
├── run_junction_J1.bat       # Run Junction J1
├── run_junction_J2.bat       # Run Junction J2
├── run_junction_J3.bat       # Run Junction J3
│
├── requirements.txt          # Dependencies
└── README.md                 # Documentation
```

---

# 🚀 Getting Started

## Install Dependencies

```bash
pip install -r requirements.txt
```

Install:

* SUMO
* Python 3.10+
* Mosquitto MQTT Broker

---

## Run Baseline

```bash
python baseline_system.py
```

---

## Train Model

```bash
python train_model.py
python export_to_onnx.py
```

---

## Run Adaptive Edge AI

```bash
python adaptive_signal.py
```

---

## Run MQTT Swarm Controller

```bash
python adaptive_signal_mqtt.py
```

---

## Launch Dashboard

```bash
python mqtt_dashboard.py
```

---

# 📚 Research Foundation

This work combines concepts from:

* Swarm Intelligence
* Multi-Agent Systems
* Edge AI
* Intelligent Transportation Systems
* Emergency Vehicle Preemption
* Distributed IoT Communication
* Reinforcement Learning (Future Extension)

---

# 🔮 Future Roadmap

### Short-Term

* Real CCTV Integration
* Multi-Junction Pilot Deployment
* Emergency Vehicle Detection

### Mid-Term

* Multi-Agent Reinforcement Learning
* DQN / PPO Signal Optimization
* Traffic Forecasting

### Long-Term

* Smart City Integration
* V2X Communication
* Predictive Congestion Management
* Sustainability-Aware Signal Control

---

# 💰 Deployment Feasibility

### Single Junction Pilot

| Component     | Cost    |
| ------------- | ------- |
| Edge Hardware | ₹65,000 |
| Integration   | ₹25,000 |
| Networking    | ₹10,000 |

### Total CAPEX

```text
₹1,00,000 per junction
```

### Expected Benefits

* 25–30% Delay Reduction
* 20%+ Emission Reduction
* Faster Emergency Response
* Improved Traffic Throughput

---

# 👨‍💻 Team InnovateX

### KPIT Sparkle Techathon – National Finalist

**Project:** Swarm Intelligence-Based Smart Traffic Management for Indian Cities

**Team Members**

* Sanjana MS
* Akshaya Swati R
* Yuvashree M
* Mabel Dannee S

**Mentor**

* Varun CM
* Associate Professor
* RMK Engineering College

---

# 🌟 Vision

**“Transforming traditional traffic signals into intelligent, adaptive, and cooperative intersections through Edge AI and Swarm Intelligence.”**
