---
layout: page
title: Surgical Suturing Simulation
description: Deformation, cutting, needle insertion and knot tying in one real-time scene
img: assets/img/covers/suture.jpg
importance: 2
category: research
---

One real-time GPU simulation covers the whole procedure in a single scene: incision, bleeding, coagulation, needle driving, suturing and knot tying. The robot is modeled on ARTS {% cite ge2026arts %}; all geometry shown is a simplified stand-in.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_summary.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true controls=true %}
    </div>
</div>
<div class="caption">
    An overview of the subtasks, followed by a four-bite running suture that closes an incision. Insets: robot cell and tissue strain. Plot: mean wound opening along the wound over the procedure.
</div>

- GPU physics engine for surgical simulation, built on NVIDIA Warp {% cite macklin2022warp --file references %} / Newton; runs in real time under teleoperation.
- Soft tissue, suture thread, needle and instruments interact through contact; the tissue model also covers bleeding and bipolar coagulation.
- Used to generate synthetic data and to train reinforcement learning and imitation learning policies for autonomous suturing.

#### Subtasks

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_instrument_tie.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true controls=true %}
        <div class="caption">Instrument tie: two needle drivers wrap the suture and cinch a knot.</div>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_running_suture.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Running suture</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_simple_interrupted_suture.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Simple interrupted suture</div>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_needle_passage.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Driving the needle through both wound edges</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_suture_pull_through.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Pulling the suture through</div>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_wound_edge_eversion.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Everting the wound edge with forceps</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_bipolar_coagulation.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Bipolar coagulation</div>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_incisional_bleeding.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Incision and bleeding</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_needle_transfer.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Passing the needle between drivers</div>
    </div>
</div>

#### References

<div class="publications">

{% bibliography --cited --group_by none %}
{% bibliography --file references --cited --group_by none %}

</div>
