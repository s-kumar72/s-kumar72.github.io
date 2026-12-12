---
title: "Projects"
permalink: /projects/
author_profile: false
---

{% include site-style.html %}

<ul class="jump">
<li><a href="#transparent-object-manipulation">Transparent Object Manipulation</a></li>
<li><a href="#vlm-symbolic-planner">VLM-Based Symbolic Planner</a></li>
<li><a href="#sidewalk-sidekick">Sidewalk Sidekick</a></li>
<li><a href="#flute-musician">Flute Musician</a></li>
<li><a href="#skin-lesion-detection-model">Skin Lesion Detection Model</a></li>
</ul>

## Multimodal Transparent Object Manipulation {#transparent-object-manipulation}

<p class="proj-meta">CMU Introduction to Deep Learning (11-785), Fall 2026 to present · Team of 4</p>

Transparent objects are hard for robots to perceive. Depth cameras return holes or see straight through glass, and RGB alone often misses it. Thermal cameras can show glass clearly, but they also fail when the glass object and the scene background are the same temperature (thermal crossover). This project asks whether a robot can learn *when* to trust each sensor and use that to grasp glass objects reliably.

**My contributions**

1. **Simulation and data pipeline:** a MuJoCo scene with a Kinova Gen3 lite arm, simulated RGB, depth, and thermal cameras that reproduce real failure modes (depth holes on glass, thermal crossover), five transparent objects, a scripted teacher, and demo datasets in Diffusion Policy's format.
2. **Reliability-aware fusion network:** I extended an RGB-thermal glass segmentation model to RGB-D-thermal. Each sensor has its own ResNet-18 encoder, and a fusion transformer gives each sensor a weight for each image patch. Bounded gate scores, random sensor damage during training, and a small gate-supervision loss make the weights respond to sensor failures.
3. **Policy integration and ablation design:** I used the fusion network as the image encoder for Diffusion Policy and designed the ablation study, covering pre-training, the sensor weights, the readout, and individual sensors.

**Results**

- The segmentation network reaches **82% glass IoU** in sim, and the thermal weight drops from **0.29 to 0.05** when thermal crossover hides the glass.
- A full-resolution keypoint readout (spatial softmax) raised grasp success to **53%, compared with 43%** for the RGB-D-thermal baseline over three seeds. It also cut the median grasp miss from **3.3 cm to 1.1 cm**. Most of the gain is in scenes where depth can't see the glass.
- Ablations showed that pre-training on glass masks is essential: success falls to 2% without it. They also showed that the sensor weights become equal once the policy is trained. That points to readout precision, not reliability weighting, as the main bottleneck.

<p><a class="btn-link" href="https://github.com/s-kumar72/multimodal-transparent-object-manipulation">GitHub repository</a><a class="btn-link" href="/files/multimoda-transparent-object-manipulation-report.pdf">Final report (PDF)</a></p>

## VLM-Based Symbolic Planner with Constraints {#vlm-symbolic-planner}

<p class="proj-meta">CMU Robot Autonomy, Fall 2026 · Team of 4</p>

A Franka Panda spells 3–6 letter words with lettered, colored cubes on a 3×6 table grid. The user types a word and, optionally, a plain-English constraint such as "vowels red and consonants blue" or "never put R in the center." The VLM's only job is to translate. It fills in the parts of the planning problem that would normally be written by hand, and a classical planner does the actual planning.

**How it works**

1. **Perception:** Gemini Robotics-ER 2 reads one overhead image into a list of blocks, each with a row, column, letter, and color, using a strict response schema. Each answer is checked against the grid (cells in bounds, known colors, one block per cell). The model is asked again until two valid answers agree. After that first look, the robot keeps its own record of the table.
2. **Goals and constraints:** For each command, the VLM gets the PDDL domain, the current state, the word, and the constraint. It returns a PDDL goal, PDDL3 trajectory constraints, and an optional extra precondition on moves. The code then checks that every arrangement the goal allows actually spells the word. If one doesn't, the error goes back to the model to fix.
3. **Planning:** A\* search checks the constraint after every move and drops a path as soon as it breaks the constraint (formula progression). This means a rule like "never put R in the center" holds at every step, not just at the end.
4. **Execution:** Each move is a pick-and-place, built first in MuJoCo and then run on the real Franka through frankapy. A short hand-guided calibration covers the differences between simulation and the real robot.

**My contributions:** I led the VLM integration. I proposed using response schemas for every model output, discretized the table into a symbolic grid, and built the Gemini perception pipeline with its consistency checks and two-vote agreement.

**Results:** On 7 test commands from the same starting layout, the planner found a shortest plan of 3–4 moves for every one, expanding at most 32 states.

**Limitations:** Perception runs only once and execution is open loop, so a misread block or a missed grasp goes unnoticed. The natural next step is to look at the table again after each move.

<p><a class="btn-link" href="https://github.com/s-kumar72/vlm-based-symbolic-planner">GitHub repository</a><a class="btn-link" href="/files/vlm-symbolic-planner-report.pdf">Final report (PDF)</a><a class="btn-link" href="https://youtu.be/ST0Utlv0ckA">Final video</a></p>

## Sidewalk Sidekick {#sidewalk-sidekick}

<p class="proj-meta">Georgia Tech Mechanical Engineering Capstone, Spring 2026</p>

<p><span class="award">Overall Honorable Mention at the Spring 2026 Capstone Expo, out of 230+ teams</span></p>

Navigating complex urban terrain is a challenge for blind and visually impaired people (BVIPs). Common obstacles include uneven sidewalks, curbs, construction zones, and transient barriers. White canes and guide dogs remain the main aids for obstacle detection and navigation, but they fall short at detecting non-ground-based obstacles and at guiding users to unfamiliar locations.

Sidewalk Sidekick is an integrated platform for navigation and contextual guidance. It has two main components:

1. **Robotic guidance platform:** an 8-DOF wheeled quadruped with a LIDAR and an RGB-D camera for environmental awareness and path planning.
2. **Ergonomic handle:** a Bluetooth-enabled handle with integrated electronics that lets the user control the device physically (button press) or by voice (bone conduction headset).

**Highlights**

- Wheeled quadruped platform with 8 actuators
- Electrical architecture for both the quadruped and the user-facing handle
- Local costmap for path planning around obstacles
- Obstacle classification model trained on a YOLO dataset

<div class="video-wrap">
<iframe src="https://www.youtube.com/embed/_x3aDHAftAU?si=fcQCIv5cPWDUNzEL" title="Sidewalk Sidekick demo video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen loading="lazy"></iframe>
</div>

<p><a class="btn-link" href="/files/ExpoPres%20(1).pdf">Expo presentation (PDF)</a></p>

---

## Flute Musician {#flute-musician}

<p class="proj-meta">Mechatronics course final project (ME 4405), Georgia Tech</p>

The question behind this project:

> Can we replicate the embouchure technique and synchronize with physical key combinations to play a flute using mechanical design and mechatronics?

The robot has four subsystems:

1. **Mouthpiece and pneumatics:** supply airflow through a 3D-printed mouthpiece to produce sound. A bullet valve replicates tongue articulation.
2. **Key articulation:** servos actuate the keys through a cable drive to execute the correct fingerings. The servos sit on linear rails so their positions can be adjusted in place.
3. **Flow control:** a stepper motor adjusts airflow for each note using experimentally derived steps that give the best tone.
4. **Sensing and feedback:** a microphone monitors the flute's output frequency and triggers a tuning sequence.

<figure>
<img src="/images/Slide3.jpg" alt="Flute Musician system snapshot" loading="lazy">
<figcaption>System snapshot</figcaption>
</figure>

<figure>
<video controls preload="metadata" playsinline>
<source src="/files/Mary_Had_A_Little_Lamb.mp4" type="video/mp4">
</video>
<figcaption>The robot playing "Mary Had a Little Lamb"</figcaption>
</figure>

---

## Skin Lesion Detection Model {#skin-lesion-detection-model}

<p class="proj-meta">Machine learning course final project (CS 4641), Georgia Tech</p>

Skin cancer is one of the most common cancers worldwide, and early detection is crucial for effective treatment. This project predicts the type of skin lesion using the HAM10000 dataset, which has 10,015 dermatoscopic images of pigmented skin lesions.

I implemented three models:

1. **K-Means:** an unsupervised approach to see whether the data has natural groupings.
2. **SVM:** addressed class imbalance with minority-class augmentation and dimensionality reduction.
3. **CNN:** built to capture spatial patterns like color, texture, and shape, which are critical for telling lesion types apart.

<p><a class="btn-link" href="/files/CS_4641_Final_Report.pdf">Final report (PDF)</a></p>
