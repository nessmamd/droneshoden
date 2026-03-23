

# Autonomous Drone Vulnerability Scanner

## Phase 1: Environment Setup
- Install ROS2 (Humble or Iron) on Ubuntu and set up your development workspace
- Set up a Gazebo simulation environment, which is the standard ROS physics simulator
- Get a Shodan API key (student discount available) and test basic queries in Python
- Set up your project repo with a clean folder structure separating drone, scanner, and dashboard modules
- Tools to install: ROS2, Gazebo, Python 3.10+, Shodan Python library, Docker for containerization

---

## Phase 2: Drone Simulation 
- Spawn a simulated drone (use PX4 or ArduPilot firmware, both integrate with ROS2) in Gazebo
- Implement autonomous waypoint navigation using ROS2 Nav2 stack so the drone can fly a predefined path without manual control
- Add a simulated network environment in Gazebo by placing virtual "devices" at physical coordinates that the drone flies over
- Implement SLAM (Simultaneous Localization and Mapping) so the drone builds a map of the environment as it moves
- Key files to write: drone_controller.py, waypoint_planner.py, slam_node.py

---

## Phase 3: Network Scanning Integration
- When the drone reaches a waypoint, trigger a Shodan API call for that geographic region or IP range
- Query Shodan for exposed devices filtered by ICS protocols: Modbus (port 502), DNP3 (port 20000), BACnet (port 47808), and exposed cameras (port 554 RTSP)
- Parse and store results in a PostgreSQL database, tagging each finding with the drone's coordinates at time of scan
- Write a device fingerprinter in Rust for high performance parsing of raw Shodan JSON responses (this expands your Rust usage from Tesla)
- Implement a vulnerability scorer that ranks each device by exposure severity based on protocol type, open ports, and last seen timestamp
- Key files to write: shodan_scanner.py, device_fingerprinter.rs, vulnerability_scorer.py

---

## Phase 4: ML Anomaly Detection 
- Train a classification model in PyTorch that categorizes scanned devices into: industrial controller, exposed camera, database, or unknown
- Use ResNet or a lightweight Vision Transformer on device banners and metadata to cluster similar device types, directly applying your Tesla experience
- Implement a time-series anomaly detector using an LSTM that flags when a device that was previously offline suddenly reappears exposed
- Add a vulnerability lifespan predictor that estimates how long a newly exposed device will remain unpatched based on region, ISP, and device type
- Key files to write: device_classifier.py, anomaly_detector.py, lifespan_predictor.py

---

## Phase 5: Threat Report Generator 
- After each drone flight simulation, auto-generate a structured PDF threat report using Python's ReportLab library
- Reports should include: map of flagged devices, vulnerability scores, protocol breakdown, and ML-predicted lifespan for each exposure
- Integrate an LLM (Anthropic API) to write a natural language executive summary of the threat landscape automatically
- Key files to write: report_generator.py, llm_summarizer.py

---

## Phase 6: Full Stack Dashboard 
- Build a React frontend with a live map (use Mapbox or Leaflet.js) that shows the drone's current position and flags vulnerable devices in real time
- Backend in Flask or FastAPI connected to your PostgreSQL database
- Add WebSocket support (your Wikipedia Race Game experience) for real-time drone telemetry updates on the dashboard
- Display time-series graphs of vulnerability trends, protocol exposure breakdowns, and device lifespan predictions
- Key files to write: App.tsx, MapView.tsx, api.py, websocket_handler.py

---

## Phase 7: Hardening and Documentation 
- Containerize everything with Docker and write a docker-compose file so the entire stack spins up in one command
- Write a proper README with architecture diagrams, setup instructions, and demo GIFs
- Record a demo video of the full simulation running end to end
- Write up findings as a short research paper or blog post, which makes it publishable and citable

---

## Tech Stack Summary
- **Robotics:** ROS2, Gazebo, PX4, Nav2, SLAM
- **Languages:** Python, Rust, TypeScript, C
- **ML:** PyTorch, ResNet, Vision Transformer, LSTM
- **Backend:** FastAPI, PostgreSQL, WebSockets
- **Frontend:** React, Mapbox/Leaflet.js
- **DevOps:** Docker, Git CI/CD
- **APIs:** Shodan, Anthropic

---
