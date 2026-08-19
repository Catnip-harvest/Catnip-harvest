## Hoang Quoc Viet

Builder across AI, data, software, automation and physical systems. Ho Chi Minh City.

I work on robots that have to survive contact with the real world, and on the unglamorous data
plumbing around them. Reading Logistics Technology at UEH University, researching at OpenLab.
Coursework finished Jun 2026, thesis defence Dec 2026, available full-time now.

**[vizhoang.vercel.app](https://vizhoang.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/vizhoang)** · 84.viethoang@gmail.com

### What I am working on

**Dual SO-101 teleoperation and ACT imitation learning.** 250 physical demonstration episodes,
an Action Chunking with Transformers policy through LeRobot, evaluated in repeated five-episode
batches rather than cherry-picked runs. Rollout instability turned out to be lighting and camera
viewpoint, not the model. The fix was a rigid CAD-designed camera mount.

**Smart AS/RS capstone.** Project lead, 5-member team. An AGV base, a dual-crane lift and a
6-DOF arm coordinated through an Isaac Sim digital twin, built at 1:5 scale. The point was to
remove the human picking station that a suction-cup SCARA forces you to keep. It picks cubes.
That is where the demo stops.

**Mira on the edge.** Vietnamese ASR at 189 ms and Qwen2.5-0.5B at 20.09 tok/s prefill, running
on an Arduino UNO Q with 1737 MB of RAM and no swap. Q4_0 beat Q4_K_M because llama.cpp repacks
Q4_0 for ARM. Grasping does not work yet: the step from image coordinates to joint angles is
missing, and the repo says so.

### How I work

I publish the number I measured and name the part that does not work. On the edge build that
meant three failures root-caused rather than worked around: a power crash traced to one USB-C
port both powering the board and back-feeding a nested hub, a wake word that never fired
mid-sentence because it was trained only on isolated words, and a system prompt that cost 70
seconds a turn until prompt caching went in.

It also meant rejecting MolmoAct2 on measurement, at 1.18x signal-to-noise and indistinguishable
from noise, rather than shipping it and hoping.

### Stack

**Robotics** ROS 2, MoveIt, Nav2, URDF, Isaac Sim, Omniverse, Gazebo, LeRobot, 2D LiDAR SLAM

**Robot learning** ACT, imitation learning, demonstration collection, rollout evaluation

**Edge inference** llama.cpp on ARM, GGUF quantisation benchmarking, Zipformer ASR, Piper TTS

**Software and data** Python, C++, Linux, Docker, FastAPI, PyTorch, OpenCV, SQL, pandas, n8n

**Hardware** SO-101 arms, AMR bases, ESP32-class microcontrollers, CAD, 3D printing

### Recognition

Top 5, Agentic AI Build Week · Top 12 of 1,500, iNext Leader · Top 7 and stage presenter,
Qwen AI Build Day · Consolation Prize, CTD Scholar · Third Prize, UEH Young Researcher Award
