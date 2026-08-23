# Hady Hesham

Aerospace engineer working on perception and learning for systems that touch the physical world.

Cairo, Egypt. Currently teaching embedded C at ICT Hub Egypt, where I also design the curriculum.

### What I work on

**Perception on constrained hardware.** My graduation project is a hexapod robot running a five-node ROS 2 pipeline: stereo capture from an OAK-D SR, YOLOv8 detection, depth estimation, object selection with obstacle checking, and coordinate transform into the robot frame. The interesting engineering problem was not the model. It was that perception and actuation have incompatible timing requirements, so the system is split across a Jetson running Linux and an Arduino Mega running bare firmware, with a serial protocol and a watchdog between them.

**How fields validate themselves.** I read a lot of papers and I have become interested in a specific question: when a research community reports progress, what is it actually measuring? I have now written two systematic reviews that try to answer that quantitatively rather than narratively.

### Selected work

**[hexapod-perception](https://github.com/HadyMekawi/hexapod-perception)** - Real-time computer vision pipeline on edge hardware. ROS 2, YOLOv8, DepthAI, Jetson, Arduino. Also does 360-degree room scanning with image stitching and path planning.

**[interceptor-guidance-gap-analysis](https://github.com/HadyMekawi/interceptor-guidance-gap-analysis)** - 57 papers read in full text, scored against 13 dimensions of engineering realism. The headline result: 0% report hardware-in-the-loop validation, 4% run six-degree-of-freedom simulation, and 5% include autopilot dynamics inside their stability proofs.

**Deep Reinforcement Learning for Spacecraft Thermal Control** - Lead author. Systematic review of 61 primary studies (2018-2025), PRISMA-style protocol screening 284 records across IEEE Xplore, ScienceDirect, SpringerLink, AIAA ARC and arXiv.

### Tools

Python, C, C++ | PyTorch, TensorFlow, OpenCV, Ultralytics | ROS 2, DepthAI | NVIDIA Jetson, Raspberry Pi, STM32, ESP32, Arduino | Linux, Git

### A thing I believe

Most reported progress is unmeasured. When I built the perception pipeline I could describe every design decision, but I could not tell you its p95 latency, and that gap bothered me more than any missing feature. The same instinct is what produced the coverage matrix: it is easy to read fifty-seven papers and form an impression, and much harder to say what fraction of them enforce a seeker field-of-view constraint. The second is worth more.

Reach me at hadyheasham115@gmail.com or on [LinkedIn](https://linkedin.com/in/hadyhesham-755b46272).
