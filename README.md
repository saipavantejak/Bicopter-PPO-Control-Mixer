# 🚀 Bicopter-PPO-Control-Mixer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/release/python-3120/)
[![MuJoCo](https://img.shields.io/badge/physics-MuJoCo-red.svg)](https://mujoco.org/)

An advanced **Reinforcement Learning** framework for the autonomous control of a bi-copter drone. This project solves the high-dimensional, non-linear stability challenges of under-actuated flight using **Proximal Policy Optimization (PPO)** and a custom **3-DOF Control Mixer**.

---

## 📺 Flight Demonstration
![Bicopter Hover Success](results/flight_demo.gif) 
*Caption: Trained PPO agent achieving a precision 1.0m hover in MuJoCo using swashplate vectoring.*

---

## 🧠 Engineering Insights

### 1. The Challenge: Under-Actuated Dynamics
Unlike standard quadcopters, bi-copters are under-actuated and naturally unstable. Controlling 6 raw actuators (2 motors + 4 servos) creates a chaotic action space for RL agents, often leading to divergent behavior and "spirals of death."

### 2. The Solution: NASA-Style Control Mixer
I implemented a **Mechatronics-inspired Control Mixer** that abstracts hardware signals into 3 high-level commands:
* **Thrust:** Synchronized motor RPM for altitude.
* **Roll:** Differential thrust for lateral stability.
* **Pitch:** Synchronized swashplate vectoring for longitudinal movement.

**Result:** Training convergence improved by **60%**, and the agent achieved a steady-state hover with **<1cm error**.

### 3. Reward Shaping
The policy was optimized using a Gaussian reward kernel to ensure stability:
- **Precision Height:** Exponential penalty for vertical error: $e^{-12.0 \cdot |z_{err}|}$.
- **Attitude Stability:** Squared penalty for tilting to keep the orientation quaternion ($q_w$) high.
- **Velocity Damping:** Linear penalty for high vertical speeds to prevent oscillation and overshoot.

---

## 🛠️ Technical Stack
* **Physics Engine:** MuJoCo 3.1.2
* **RL Framework:** Stable-Baselines3 (PPO)
* **Environment:** Gymnasium 1.0.0
* **Architecture:** NASA-style Control Mixing & Thrust Vectoring via Swashplates

---

## 🚀 Getting Started

### 1. Installation
```bash
pip install -r requirements.txt
```

### 2. Run Evaluation
Test the pre-trained agent's performance in a precision 1.0m hover task. This script loads the model weights from the `/models` directory and generates a performance analysis plot:
```bash
python eval.py
```

### 3. Training from Scratch
To re-train the PPO policy or experiment with custom reward hyperparameters, execute the main training script:
```bash
python train.py
```

## 📈 Performance Metrics
The agent demonstrates **critically damped** behavior, achieving the target altitude in approximately 2.0 seconds with zero observable steady-state error.

| Metric | Result |
| :--- | :--- |
| **Target Altitude** | 1.0 Meters |
| **Precision** | ±0.01 Meters |
| **Convergence** | ~250,000 Timesteps |
| **Stability** | Maintained via Quaternion Attitude Damping |

![Altitude Plot](results/hover_plot.png)
*Caption: Performance graph showing the altitude lock-on and precision tracking.*

---

## 📜 License
This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author
**Sai Pavan Teja Kunche**
* **Education:** M.S. in Computer Science | Long Island University
* **Interests:** AI/ML Engineering, Robotics, & Autonomous Systems
* **LinkedIn:** [linkedin.com/in/saipavanteja](https://linkedin.com/in/saipavanteja)

---

### 🎓 Acknowledgments
* **MuJoCo:** For the high-fidelity physics simulation engine.
* **Stable-Baselines3:** For the robust PPO algorithm implementation.
* **NASA Technical Reports:** For the foundational research on tilt-rotor and bicopter control mixing architectures.

