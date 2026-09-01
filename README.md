# Hady Hesham

Aerospace engineer working on perception and machine learning for systems that touch the physical world.

Cairo, Egypt. I teach embedded C at ICT Hub Egypt and design the curriculum there.

### What I work on

**Perception on constrained hardware.** My graduation project is a hexapod robot running a ROS pipeline: stereo capture from an OAK-D SR, YOLO detection, depth estimation, obstacle mapping, and a planner that drives the gait. It also scans a room before it walks, rotating in 45-degree steps and stitching eight frames into one panorama so every obstacle is labelled with its bearing before the first step. The interesting problem was not the model. It was that perception and actuation have incompatible timing requirements, so the system is split across a Raspberry Pi running Linux and an Arduino Mega running bare firmware, with a serial protocol, a heartbeat and a watchdog between them. Most of the debugging happened at that boundary.

**How fields validate themselves.** I read a lot of papers and I keep coming back to one question: when a research community reports progress, what is it actually measuring? I have written two systematic reviews that try to answer that with numbers instead of impressions.

### Selected work

**[hexapod-perception](https://github.com/HadyMekawi/hexapod-perception)** - Vision, room scanning and gait planning on edge hardware. ROS, YOLO, DepthAI, Raspberry Pi, Arduino.

**[interceptor-guidance-gap-analysis](https://github.com/HadyMekawi/interceptor-guidance-gap-analysis)** - 57 papers read in full text, scored against 13 dimensions of engineering realism. None report hardware-in-the-loop validation, 4% run six-degree-of-freedom simulation, and 5% include autopilot dynamics inside their stability proofs.

**Deep Reinforcement Learning for Spacecraft Thermal Control** - Lead author. Systematic review of 61 primary studies (2018-2025), PRISMA-style protocol screening 284 records across IEEE Xplore, ScienceDirect, SpringerLink, AIAA ARC and arXiv.

### Tools

Python, C, C++ | PyTorch, OpenCV, Ultralytics | ROS, DepthAI | Raspberry Pi, Arduino | Linux, Git

### A thing I believe

Most reported progress is unmeasured. When I built the perception pipeline I could explain every design decision in it, but I could not tell you its p95 latency, and that bothered me more than any missing feature. The same instinct produced the coverage matrix. It is easy to read fifty-seven papers and form an impression. It is much harder to say what fraction of them enforce a seeker field-of-view constraint, and that number is worth more.

Reach me at hadyheasham115@gmail.com or on [LinkedIn](https://linkedin.com/in/hadyhesham-755b46272).
