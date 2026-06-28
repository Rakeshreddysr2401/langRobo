# LangRobo

### A personal robot you can talk to.

**Just say what you need — it understands, thinks, and does it.** Like a helper at home that listens, looks around with its camera, and moves to where you point it. No app to tap through, no menus — you speak the way you'd speak to a person, and it figures out the rest.

<p align="center">
  <img src="docs/robot.png" alt="LangRobo — 4-wheel rover with a camera head and an expressive LED face (design rendering)" width="340">
  <br>
  <em>LangRobo — design rendering. A real-build photo is coming soon (see <a href="docs/LangRobo-Overview.pdf">the overview deck</a>).</em>
</p>

**▶️ Watch the POC videos: [YouTube — @LangRobo](https://www.youtube.com/@LangRobo)**  ·  **📑 [Project overview deck (PDF)](docs/LangRobo-Overview.pdf)**

---

## It already works (early prototype)

This isn't a concept video — a rough, single-setup build runs **today**, and every piece is real:

- ✅ It **hears you and talks back** (wake-word → speech-to-text → text-to-speech)
- ✅ It **understands and answers** your questions
- ✅ It **sees the room** with its camera and reasons over what it sees
- ✅ It places a **real food order** by voice (e.g. *"LangRobo, order me a biryani"*)
- ✅ The **rover actually drives** — toward you, toward a named object, or to a point

### Why it's different — private, and truly yours

| | |
|---|---|
| 🏠 **Stays home** | The "brain" runs on the robot itself — your voice and camera frames aren't shipped to some company's cloud. |
| 💸 **No bills** | No per-question subscription. Once it's built, using it is basically free. |
| 🧩 **Grows with you** | New skills are added like apps — no new robot each time. |

---

## Under the Hood

A voice- and vision-driven mobile robot built on a **LangGraph "brain"** and a **distributed ROS 2 (Jazzy) nervous system**. Cognition is split across three boards plus an off-board LLM server, each doing what it's best at.

> This repository unifies the two halves of the project — the **Jetson** perception/voice stack and the **Pi 5** reasoning/control stack — into a single repo, with a top-level architecture overview and the project materials.

---

## The System at a Glance

```
┌──────────────┐   HTTP (OpenAI-compatible)   ┌─────────────────────────────┐
│   Mac Mini   │ ◄──────────────────────────► │ Gemma 3n multimodal (GGUF)  │
│  llama.cpp   │                              │  LLM + VLM "look()" reasoning│
└──────┬───────┘                              └─────────────────────────────┘
       │ HTTP
       ▼
┌──────────────┐      ROS 2 (Ethernet DDS)     ┌──────────────┐   WiFi micro-ROS  ┌────────┐
│   Pi 5       │ ◄───────────────────────────► │   Jetson     │   UDP :8888       │ ESP32  │
│  [pi5/]      │                               │  Orin Nano   │ ────────────────► │ wheels │
│              │                               │  [jetson/]   │                   └────────┘
│ LangGraph    │  /voice/user_input  ◄──STT──  │ Voice: wake/ │
│ supervisor   │  /voice/robot_speech ──TTS─►  │  STT/TTS     │
│ + agents     │  /vision/target     ──────►   │ Vision:      │
│ + micro-ROS  │  /vision/target_result ◄───   │  camera +    │
│   agent      │  /goal_pose         ──────►   │  YOLOv8n     │
└──────────────┘  /cmd_vel           ◄──Nav2─  │  (+ Isaac    │
                                               │  ROS SLAM/   │
                                               │  Nav2: future)│
                                               └──────────────┘
```

> 📐 Full hand-drawn system design: **[docs/architecture-diagram.png](docs/architecture-diagram.png)** (rendered in [ARCHITECTURE.md](ARCHITECTURE.md)).

| Board | Folder | Role |
|---|---|---|
| **Jetson Orin Nano 8GB** | [`jetson/`](jetson/) | Pure perception + voice: camera, wake-word, STT (Whisper), TTS (Kokoro), YOLOv8n object directions, and the future Isaac ROS SLAM / Nav2 / nvblox stack. |
| **Raspberry Pi 5 8GB** | [`pi5/`](pi5/) | The brain: a LangGraph supervisor + agent graph, the ROS 2 ↔ LangGraph bridge, and the micro-ROS agent that drives the ESP32. |
| **ESP32** | [`pi5/ESP_32_frimware/`](pi5/ESP_32_frimware/) | 4-wheel motor controller over micro-ROS (WiFi UDP). |
| **Mac Mini** | — | `llama.cpp` server hosting Gemma 3n (multimodal LLM/VLM) over HTTP. |

---

## How a Turn Flows

1. You say *"hey jarvis…"* → Jetson **wake-word** → **STT** publishes `/voice/user_input`.
2. Pi 5 **LangGraph** receives it; the **supervisor** routes to an agent (chat, vision, navigate, status, food-ordering…).
3. Agents call tools — `speak()`, `look()` (multimodal vision via Gemma), `navigate_to_pose()`, `navigate_to_visible_object()` (YOLOv8n visual servoing), etc.
4. Output goes back out as `/voice/robot_speech` → Jetson **TTS** (Kokoro), and/or `/goal_pose` / `/cmd_vel` → motion → ESP32 wheels.

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for the full system design (topics, memory budget, network topology, navigation modes).

---

## Repository Layout

```
langrobo/
├── README.md                 ← you are here (project overview)
├── ARCHITECTURE.md           ← system-level design (both boards + ESP32)
├── docs/
│   ├── robot.png                  ← design rendering
│   ├── architecture-diagram.png   ← hand-drawn system design
│   ├── LangRobo-Overview.pdf      ← product overview deck
│   └── LangRobo_Presentation.pptx
├── jetson/                   ← Jetson perception + voice stack (was: speech_vision)
│   ├── ARCHITECTURE.md, README.md, SETUP.md, Dockerfile.ai, docker-compose.yml
│   └── ai_ws/                ← voice_pkg, vision_pkg, bringup_pkg
└── pi5/                      ← Pi 5 brain + ESP32 firmware (was: pi5_ros2_ws)
    ├── ARCHITECTURE.md, README.md, SETUP.md, INTEGRATION.md
    ├── src/                  ← ai_agent (LangGraph), robot_brain, robot_interfaces
    └── ESP_32_frimware/
```

Each subfolder keeps its own detailed `README.md`, `ARCHITECTURE.md`, and `SETUP.md` — start there for hands-on build/run instructions.

---

## Getting Started

| You want to… | Go to |
|---|---|
| Understand the whole system | [ARCHITECTURE.md](ARCHITECTURE.md) · [system diagram](docs/architecture-diagram.png) |
| Build / run the **Jetson** side | [jetson/README.md](jetson/README.md), [jetson/SETUP.md](jetson/SETUP.md) |
| Build / run the **Pi 5 brain** | [pi5/README.md](pi5/README.md), [pi5/SETUP.md](pi5/SETUP.md) |
| Wire the two boards together | [pi5/INTEGRATION.md](pi5/INTEGRATION.md), [jetson/PI5_SETUP.md](jetson/PI5_SETUP.md) |
| Read the product overview | [docs/LangRobo-Overview.pdf](docs/LangRobo-Overview.pdf) |
| See the presentation | [docs/LangRobo_Presentation.pptx](docs/LangRobo_Presentation.pptx) |
| **Watch POC videos** | ▶️ [YouTube — @LangRobo](https://www.youtube.com/@LangRobo) |

### Secrets
The Pi 5 brain needs API keys (OpenAI / LangSmith / Tavily). Copy the template and fill it in — **never commit the real file**:

```bash
cp pi5/example.env pi5/.env   # then edit pi5/.env
```

---

## Roadmap — three steps from here

| | | |
|---|---|---|
| **NOW** | **It listens & acts** | Talks, answers, orders food, and the rover moves — all working today. |
| **NEXT** | **It moves on its own** | Finds its way around the home safely, without step-by-step commands. |
| **LATER** | **It does more** | Home control, errands, and memory — a genuinely helpful everyday assistant. |

On the engineering side: active development is on the **voice loop** (wake → STT → LangGraph → TTS) and **YOLOv8n object directions** ("go near the cup"). The **Isaac ROS SLAM / Nav2 / nvblox** map-navigation stack is staged for when the RealSense D555 depth camera arrives. See the per-board `ARCHITECTURE.md` build-order tables for phase detail.

---

## Being honest — the hard parts we're still solving

- **Moving safely** — getting around a real home on its own, avoiding obstacles, is genuinely hard.
- **The body** — we're software people; designing a sturdy, well-built chassis is where we'd love help.
- **Reliability** — making it work every time, in any room, not just our test setup.

---

## Come build with us

Help turn a working prototype into a real home helper — 🛠 build it with us, 🌱 back a milestone, or 📣 spread the word.

- **Repo:** [github.com/Rakeshreddysr2401/langrobo](https://github.com/Rakeshreddysr2401/langrobo)
- **Videos:** [YouTube — @LangRobo](https://www.youtube.com/@LangRobo)
- **Contact:** rakeshreddysr2401@gmail.com
