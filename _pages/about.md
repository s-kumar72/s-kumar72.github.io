---
permalink: /
title: "Robotics Portfolio"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

{% include site-style.html %}

<style>
  /* The intro below replaces the default page title on the homepage only */
  .page__title, #page-title { display: none; }
</style>

<section class="intro" aria-label="Introduction">
<img class="intro__photo" src="/images/sadhana-headshot.jpg" alt="Sadhana Kumar" onerror="this.style.display='none'">
<div>
<h1>Sadhana Kumar</h1>
<p>Hi! I'm a graduate student in <strong class="hl">Robotic Systems Development (MRSD)</strong> at <strong class="hl">Carnegie Mellon University</strong>, expected to graduate in May 2028. I graduated from <strong class="hl">Georgia Tech</strong> in May 2026 with a BS in Mechanical Engineering and a minor in Robotics.</p>
<p>I'm interested in <strong class="hl">robot learning</strong>, <strong class="hl">multimodal sensing and perception</strong>, <strong class="hl">human-robot interaction</strong>, and <strong class="hl">autonomous systems</strong>, especially robots that must operate in challenging real-world environments. My experience spans perception, simulation, autonomy, and hardware-software integration on mobile and assistive platforms.</p>
<p class="buttons"><a class="button" href="mailto:sadhanak@andrew.cmu.edu">Email</a><a class="button" href="https://github.com/s-kumar72">GitHub</a><a class="button" href="https://www.linkedin.com/in/sadhana--kumar">LinkedIn</a></p>
</div>
</section>

<h2 class="section-title wide" id="projects">Projects</h2>

<div class="projects projects--wide wide">

<div class="project">
<a href="/projects/#transparent-object-manipulation"><img src="/images/fig_sensors-1.png" alt="Simulated RGB, depth, and thermal views of a transparent glass in MuJoCo" loading="lazy"></a>
<h3><a href="/projects/#transparent-object-manipulation">Multimodal perception for transparent object manipulation</a></h3>
<p class="when">CMU Deep Learning (11-785) · Fall 2026 to present</p>
<p>A reliability-aware RGB, depth, and thermal fusion network that weights each sensor per image patch, used as the image encoder for a Diffusion Policy that grasps glass objects.</p>
<p class="buttons"><a class="button button--small" href="/projects/#transparent-object-manipulation">Details</a><a class="button button--small" href="https://github.com/s-kumar72/multimodal-transparent-object-manipulation">GitHub</a><a class="button button--small" href="/files/multimoda-transparent-object-manipulation-report.pdf">Report</a></p>
</div>

<div class="project">
<a href="https://mrsdprojects.ri.cmu.edu/2027teamg/"><img src="/images/uav-radar.jpg" alt="Top-down radar intensity map from the drone's sensor, showing returns from walls and objects around the radar" loading="lazy"></a>
<h3><a href="https://mrsdprojects.ri.cmu.edu/2027teamg/">FireFlight: comprehensive situational awareness for firefighters</a></h3>
<p class="when">CMU MRSD capstone · Fall 2026 to present</p>
<p>An autonomous drone and a sensor-equipped firefighter helmet that map a fire scene together. The drone senses with thermal, radar, and RGB, the helmet with thermal and radar, and collaborative SLAM (C-SLAM) merges what both see into a single live map for fire command.</p>
<p class="buttons"><a class="button button--small" href="https://mrsdprojects.ri.cmu.edu/2027teamg/">Website</a></p>
</div>

<div class="project">
<video src="/files/vlm-sim.mp4" autoplay loop muted playsinline preload="metadata" aria-label="Franka arm moving blocks in simulation"></video>
<h3><a href="/projects/#vlm-symbolic-planner">VLM-based symbolic planner with constraints</a></h3>
<p class="when">CMU Robot Autonomy · Fall 2026</p>
<p>A Franka arm that spells words with lettered, colored blocks, working from one overhead photo and a plain-English command like "never put R in the center." Gemini Robotics-ER 2 reads the table and turns the command into PDDL goals and PDDL3 constraints, then a constraint-aware A* planner finds the shortest plan that follows them. Runs in MuJoCo and on the real robot.</p>
<p class="buttons"><a class="button button--small" href="/projects/#vlm-symbolic-planner">Details</a><a class="button button--small" href="https://github.com/s-kumar72/vlm-based-symbolic-planner">GitHub</a><a class="button button--small" href="/files/vlm-symbolic-planner-report.pdf">Report</a><a class="button button--small" href="https://youtu.be/ST0Utlv0ckA">Video</a></p>
</div>

<div class="project">
<a href="/projects/#sidewalk-sidekick"><img src="/images/sidewalk-sidekick.jpg" alt="A user walking a sidewalk with the Sidewalk Sidekick robot, steering around a fallen scooter" loading="lazy"></a>
<h3><a href="/projects/#sidewalk-sidekick">Sidewalk Sidekick</a></h3>
<p class="when">Georgia Tech capstone · Spring 2026</p>
<p>A wheeled quadruped with LIDAR, RGB-D perception, and a shared-control handle that guides blind and visually impaired people around sidewalk obstacles.</p>
<p class="note">Overall Honorable Mention out of 230+ teams</p>
<p class="buttons"><a class="button button--small" href="/projects/#sidewalk-sidekick">Details</a><a class="button button--small" href="https://youtu.be/_x3aDHAftAU">Video</a></p>
</div>

<div class="project">
<a href="/research/#nova"><img src="/images/Slide4.jpg" alt="NOVA rover platform overview" loading="lazy"></a>
<h3><a href="/research/#nova">NOVA rover</a></h3>
<p class="when">Aerospace Robotics Lab, Georgia Tech · 2025 to 2026</p>
<p>A low-cost rover for multi-agent autonomy research. I led the build and designed the electrical system and chassis integration.</p>
<p class="note">Released as open-source hardware</p>
<p class="buttons"><a class="button button--small" href="/research/#nova">Details</a><a class="button button--small" href="https://github.com/AstroX-OpenRover/NOVA2">GitHub</a></p>
</div>

</div>

<p class="more wide">Also: <a href="/projects/#flute-musician">a flute-playing robot</a>, <a href="/projects/#skin-lesion-detection-model">a skin lesion classifier</a>, and <a href="/research/#advanced-manufacturing-pilot-facility-ampf">Schlieren flow imaging</a>.</p>

<h2 class="section-title" id="experience">Experience</h2>

<ul class="rows">
<li><span>Undergraduate Researcher <span class="org">· Aerospace Robotics Lab, Georgia Tech</span></span><span class="date">2025 – 2026</span></li>
<li><span>CAD Applications Engineering Intern <span class="org">· Apple</span></span><span class="date">Summer 2024</span></li>
<li><span>Undergraduate Research Assistant <span class="org">· Advanced Manufacturing Pilot Facility, Georgia Tech</span></span><span class="date">2023 – 2026</span></li>
<li><span>Process Design &amp; Development Intern <span class="org">· The Timken Company</span></span><span class="date">Summer 2023</span></li>
<li><span>Software Engineering Intern <span class="org">· WP Engine</span></span><span class="date">Summer 2022</span></li>
</ul>

<h2 class="section-title" id="education">Education</h2>

<ul class="rows">
<li><span>MS, Robotic Systems Development <span class="org">· Carnegie Mellon University</span></span><span class="date">2026 – 2028</span></li>
<li><span>BS, Mechanical Engineering, minor in Robotics <span class="org">· Georgia Tech · Stamps President's Scholar</span></span><span class="date">2022 – 2026</span></li>
</ul>

<h2 class="section-title" id="skills">Skills</h2>

<dl class="skills">
<dt>Programming</dt>
<dd>Python, C++, ROS 2, MATLAB, Java, Arduino</dd>
<dt>Perception &amp; learning</dt>
<dd>PyTorch, computer vision, RGB-D, LiDAR, multimodal perception</dd>
<dt>Simulation</dt>
<dd>NVIDIA Isaac Sim / Omniverse, MuJoCo</dd>
<dt>CAD &amp; fabrication</dt>
<dd>SOLIDWORKS, Siemens NX / NX Open, Inventor, Teamcenter, 3D printing, waterjet, laser cutting</dd>
<dt>Embedded</dt>
<dd>STM32, I2C / UART, motor control</dd>
</dl>
