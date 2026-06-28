# LangRobo — System Architecture

This is the **system-level** view: how the three boards and the off-board LLM server cooperate to turn speech into perception, reasoning, and motion. For board-internal detail, see [`jetson/ARCHITECTURE.md`](jetson/ARCHITECTURE.md) (perception/voice) and [`pi5/ARCHITECTURE.md`](pi5/ARCHITECTURE.md) (LangGraph brain).

## System Diagram

[![LangRobo system design — Jetson (Isaac ROS perception/voice) ↔ Pi5 (LangGraph + micro-ROS) ↔ ESP32 rover, with the Mac Mini llama.cpp server and the future RealSense D555](docs/architecture-diagram.png)](docs/architecture-diagram.png)

> Hand-drawn design overview. **Left:** Jetson Orin Nano (Docker / Isaac ROS — STT, TTS, vision, future SLAM/Nav2). **Top:** Mac Mini running `llama.cpp` (Gemma/Qwen multimodal, OpenAI-compatible HTTP) — LangGraph's reasoning engine, no external API needed. **Center:** Raspberry Pi 5 running the LangGraph multi-agent graph + the ROS 2 bridge + micro-ROS agent. **Right:** the ESP32 rover (4 motors over micro-ROS) and the future RealSense D555 depth camera. (Click to view full size.)

---

## Design Principle

> **Split cognition by what each board is best at, and keep the reasoning layer hardware-free.**

- **Jetson = pure perception.** Camera, voice (STT/TTS), GPU vision (YOLOv8n now; Isaac ROS SLAM/Nav2/nvblox when the depth camera lands). No business logic.
- **Pi 5 = the brain.** A LangGraph supervisor + agent graph decides *what to do*. The graph layer imports **zero ROS 2** — only `agent_node.py` and `ros2_bridge.py` touch `rclpy`, so the entire decision logic runs and tests on any laptop.
- **Mac Mini = the heavy model.** Gemma 3n multimodal runs off-board over HTTP, because no local VLM fits the Jetson's 8 GB alongside voice.
- **ESP32 = muscle.** Receives `/cmd_vel` over micro-ROS, drives four wheels.

---

## Hardware

| Device | Role |
|---|---|
| Jetson Orin Nano 8GB | Vision, (future SLAM/Nav2), STT, TTS — pure perception |
| Logitech USB cam (Brio 100) | Current RGB source — `camera_node` → `/camera/color/image_raw` |
| RealSense D555 (PoE) | *Future* depth upgrade — enables SLAM/Nav2/nvblox over SafeDDS |
| Raspberry Pi 5 8GB | LangGraph brain, ROS 2 ↔ LangGraph bridge, micro-ROS agent |
| Mac Mini 16GB | llama.cpp server — Gemma 3n multimodal LLM/VLM over HTTP |
| ESP32 | Motor controller (4 wheels, micro-ROS over WiFi) |

---

## Network Topology

```
D555 ──PoE──┐
            └── Switch ── Jetson (eth0) ── Pi 5 ── Mac Mini
```

- ROS 2 **Jazzy**, `ROS_DOMAIN_ID=0` on all devices.
- **DDS is Ethernet-only unicast** between Jetson (`192.168.2.20`) and Pi 5 (`192.168.2.10`) over a direct cable — WiFi multicast was unreliable (router drops multicast between WiFi clients). Config in `fastdds_unicast.xml`; `interfaceWhiteList` + `initialPeersList` lock all DDS to the cable.
- WiFi (`192.168.1.x`) carries internet, the Mac Mini HTTP traffic, and ESP32 micro-ROS — none of which use DDS.
- Topic namespacing: `/voice/`, `/vision/`, `/camera/`.

---

## End-to-End Data Flow

```
USB mic → Jetson wakeword_node (CPU, openWakeWord "hey jarvis")
  → /voice/wake_detected → Jetson stt_node (Whisper small, GPU)
  → /voice/user_input ───────────────────────────────► Pi 5 LangGraph brain
                                                            │
   ┌────────────────────────────────────────────────────────┤
   │  Pi 5 supervisor routes to an agent, which may:         │
   │                                                         │
   │  • speak  → /voice/robot_speech ► Jetson tts_node (Kokoro) → USB speaker
   │  • look() → cached /camera frame ► Mac Mini Gemma (HTTP) → scene reasoning
   │  • approach object → /vision/target ► Jetson target_node (YOLOv8n)
   │                      ◄ /vision/target_result (bearing_x, rel_size, conf)
   │                      → /cmd_vel (visual servoing) ────────┐
   │  • go to location → /goal_pose ► Jetson Nav2 (future) ────┤
   └──────────────────────────────────────────────────────────┤
                                                               ▼
                                   Pi 5 micro-ROS agent → WiFi UDP :8888 → ESP32 → wheels
```

Map-based Nav2 navigation publishes `/cmd_vel` from the Jetson; both that and the Pi 5's
direct visual-servoing Twist commands converge on the Pi 5 micro-ROS agent, which forwards
every Twist to the ESP32 without routing logic.

---

## Cross-Board ROS 2 Topic Contract

| Topic | Type | From → To | Purpose |
|---|---|---|---|
| `/voice/user_input` | String | Jetson STT → Pi 5 | Triggers `graph.invoke()` |
| `/voice/robot_speech` | String | Pi 5 → Jetson TTS | Spoken response (Kokoro) |
| `/camera/color/image_raw` | Image | Jetson → Pi 5 | RGB feed; cached for Gemma `look()` |
| `/vision/target` | String | Pi 5 → Jetson | COCO class to approach (`""` = stop) |
| `/vision/target_result` | String (JSON) | Jetson → Pi 5 | `{target, found, bearing_x, rel_size, conf}` |
| `/goal_pose` | PoseStamped | Pi 5 → Jetson | Map-nav goal for Nav2 (future) |
| `/cmd_vel` | Twist | Nav2 / Pi 5 → ESP32 | Wheel velocities via micro-ROS |
| `/visual_slam/tracking/odometry` | Odometry | Jetson → Pi 5 | Robot pose from Isaac ROS SLAM (future) |

---

## The Vision Split — Two Brains, Two Jobs

| Query type | Route | Why |
|---|---|---|
| Rich description ("what room is this?", "is he wearing glasses?") | Pi 5 → Mac Mini Gemma `look()` (HTTP, compressed frame) | Needs reasoning; latency OK; no local VLM fits 8 GB |
| "Go near the cup / chair" while moving | Pi 5 → Jetson `target_node` (YOLOv8n) | Repeated, latency-critical (~33 ms local); gives bearing + proximity |

There is **no local VLM** on the Jetson: a local Moondream/Gemma FP16 (~3.75 GB) does not
fit the 8 GB board alongside Whisper + Kokoro, and quantization was incompatible. Rich
scene understanding therefore lives off-board; only YOLOv8n object-direction runs locally.

---

## Two Navigation Modes (Pi 5 brain)

- **Map-based** — `navigate_to_pose("kitchen")` → `/goal_pose` → Jetson Nav2 plans over the
  nvblox 3D map → `/cmd_vel`. Obstacle avoidance automatic. *(Future — needs D555/SLAM.)*
- **Object-based** — `navigate_to_visible_object("cup")` → set `/vision/target`, read
  `/vision/target_result`, turn/drive via direct Twist until `rel_size ≥ 0.45`. Works today
  on the mono webcam: bearing + relative size only, no metric distance, no obstacle avoidance.

---

## Build Order (Phases)

| Phase | What | Status |
|---|---|---|
| 3 | Voice loop: wake → STT → Pi 5 → TTS | **Active** — no camera needed |
| 3.5 | YOLOv8n object directions ("go near the cup") | **Active** — mono cam, no depth |
| 1 | SLAM (D555 → visual_slam → odometry) | Blocked — D555 ETA |
| 2 | Nav2 + nvblox (drive to (x,y) goal) | Blocked — needs Phase 1 |
| 4 | Full metric object-nav ("go to the chair") | Blocked — needs Phase 1 |

---

## Memory Budget — Why the Architecture Is Shaped This Way

The Jetson's 8 GB unified memory is the central constraint that pushed reasoning off-board:

| Workload (current) | VRAM/RAM |
|---|---|
| Whisper small | ~0.6 GB |
| Kokoro TTS | ~0.4 GB |
| YOLOv8n (`target_node`) | ~0.08 GB |
| OS + overhead | ~1.0 GB |
| **Total** | **~2.1 GB** ✅ |

A local VLM (~3.75 GB) would OOM once Whisper is resident — hence Gemma lives on the Mac
Mini, and the Pi 5 orchestrates. The future Isaac ROS SLAM/Nav2/nvblox stack (~2.0 GB) still
fits comfortably alongside voice.

---

## Where to Go Next

- **Jetson internals** (voice device priority, swapping STT/TTS, Isaac ROS containers, storage layout): [`jetson/ARCHITECTURE.md`](jetson/ARCHITECTURE.md)
- **Pi 5 brain internals** (graph topology, agent/tool model, thread model, llama.cpp slots, adding agents): [`pi5/ARCHITECTURE.md`](pi5/ARCHITECTURE.md)
- **Integration / bring-up**: [`pi5/INTEGRATION.md`](pi5/INTEGRATION.md), [`jetson/PI5_SETUP.md`](jetson/PI5_SETUP.md)
