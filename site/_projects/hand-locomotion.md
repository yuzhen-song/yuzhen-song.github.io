---
layout: page
permalink: /projects/hand-locomotion/
title: Quadrupedal Locomotion with a Four-Fingered Robotic Hand
description: Turning a 16-DoF robotic hand into a quadruped in MuJoCo through fingertip inverse kinematics, diagonal gait planning, and joint-space PD control.
img: assets/img/hand-locomotion/walking.gif
home_order: 0
importance: 0
category: Course Projects
links:
  - name: Code
    url: https://github.com/yuzhen-song/hand-loco-v2
---

<div class="hand-locomotion-project" markdown="1">

<p class="hand-locomotion-meta"><strong>ME 139: Robotic Locomotion, UC Berkeley</strong><br>September–December 2026 · Project leader · Course advisor: Prof. Kazerooni<br>Team: Yuzhen Song, Ava Grochowski, William Su, and Yunosuke Nakamura</p>

<p class="hand-locomotion-resources">
  <a href="https://github.com/yuzhen-song/hand-loco-v2" target="_blank" rel="noopener noreferrer">[Code]</a>
</p>

<figure class="hand-locomotion-figure hand-locomotion-cover">
  <img src="{{ '/assets/img/hand-locomotion/walking.gif' | relative_url }}" alt="Four-finger robotic hand walking on its fingertips in MuJoCo" width="640" height="360">
  <figcaption>A diagonal fingertip trot in MuJoCo.</figcaption>
</figure>

### From manipulation to locomotion

This project explores how a robotic hand can use its fingers as legs, laying the groundwork for future manipulation after detaching from an arm. Our four-finger design has 16 actuated degrees of freedom. I led the project and focused on simulation, gait planning, and control, using a free-floating MuJoCo model built from a CAD-derived URDF.

### Gait planning and control

The controller alternates diagonal finger pairs between stance and swing. Steering-joint sweeps generate forward motion, while fingertip inverse kinematics maintains the intended contact geometry. Joint-space PD control tracks the resulting reference trajectories. Reversing the sweep produces backward motion; Cartesian fingertip trajectories and numerical inverse kinematics enable lateral stepping.

<figure class="hand-locomotion-figure">
  <img src="{{ '/assets/img/hand-locomotion/forward-backward.gif' | relative_url }}" alt="Side-by-side simulation examples of forward and backward fingertip walking" width="960" height="320" loading="lazy">
  <figcaption>Forward and backward locomotion examples.</figcaption>
</figure>

<figure class="hand-locomotion-figure">
  <img src="{{ '/assets/img/hand-locomotion/lateral.gif' | relative_url }}" alt="Side-by-side MuJoCo simulations of leftward and rightward walking" width="960" height="320" loading="lazy">
  <figcaption>Leftward and rightward stepping with Cartesian fingertip trajectories. Replay at 2× speed.</figcaption>
</figure>

### Gait optimization

Across [14 simulation trials](https://github.com/yuzhen-song/hand-loco-v2/blob/main/docs/SPEED.md), I compared gait periods of 4, 3, and 2 seconds and lateral strides of 16 and 24 mm. The selected profile uses a **2 s gait period** and **24 mm lateral stride**, with the same assumed 0.30 N·m torque ceiling and command limits of 2 rad/s and 8 rad/s².

| Direction | Baseline speed | Selected speed |
| :-------- | -------------: | -------------: |
| Forward   |      9.36 mm/s | **18.80 mm/s** |
| Backward  |      9.89 mm/s | **19.00 mm/s** |
| Left      |      6.55 mm/s | **21.96 mm/s** |
| Right     |      8.21 mm/s | **21.29 mm/s** |

Speeds were measured from simulated displacement over 3.002–11.982 s of each 12 s trial, after the initial ramp. Forward speed approximately doubled, and lateral speeds increased to **2.6–3.4×** their baselines. These measurements use simulation time, independently of GIF playback speed.

### Continuous multidirectional motion

The selected profile completed a **43 s** sequence of body dips, backward walking, left and right slides, forward walking, and a standing finish. All transitions occurred in one continuous dynamics rollout, with no resets of the robot's base pose. Maximum palm tilt was **5.62°**.

<figure class="hand-locomotion-figure hand-locomotion-sequence">
  <img src="{{ '/assets/img/hand-locomotion/sequence.gif' | relative_url }}" alt="Continuous 43-second multidirectional robotic-hand sequence with the measured horizontal path shown in an inset" width="576" height="384" loading="lazy">
  <figcaption>The complete sequence at normal speed, with a trace of the simulated horizontal path.</figcaption>
</figure>

### Terrain exploration and hardware preparation

Separate [terrain trials](https://github.com/yuzhen-song/hand-loco-v2/blob/main/docs/LOCOMOTION_TASKS.md) tested inclined planes, low steps, and crouch–extension motions. On a 10° incline, shortening the gait period from 4 to 3 seconds increased uphill progress from **13.1 to 27.1 mm over 12 s**. These trials started on the inclined plane. Step traversal and jumping remained unsuccessful.

<figure class="hand-locomotion-figure">
  <img src="{{ '/assets/img/hand-locomotion/slopes.gif' | relative_url }}" alt="Comparison of the original and faster gaits on a 10-degree incline in MuJoCo" width="960" height="320" loading="lazy">
  <figcaption>10° incline: original gait on the left and faster gait on the right. Replay at 2× speed.</figcaption>
</figure>

For future hardware transfer, the project includes bounded joint trajectories and a DYNAMIXEL XC330 position-command interface with 50 Hz commands and 20 Hz feedback. **The results shown here are simulation results.** Physical walking still requires encoder calibration, actuator characterization, and contact validation.

</div>
