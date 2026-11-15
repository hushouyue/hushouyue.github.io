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
        {% include video.liquid path="assets/video/suture_needle_passage.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Driving the needle through both wound edges</div>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_incisional_bleeding.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Incision and bleeding</div>
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="assets/video/suture_bipolar_coagulation.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
        <div class="caption">Bipolar coagulation</div>
    </div>
</div>

#### Holiday demo

The same simulation, outside the operating room. Robot motion is prescribed; what it touches responds through physics. The flame, lighting and lettering are not simulated.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include video.liquid path="assets/video/holiday_breakdown_reel.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true controls=true %}
        <div class="caption">Left: render. Right: simulation, same camera and frame, colored by local strain and curvature.</div>
    </div>
</div>

<div class="d-flex justify-content-center mt-3 mb-4">
    <iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:7541858996928811008" height="1042" width="504" style="max-width: 100%; border: 0;" loading="lazy" allowfullscreen title="Holiday film on LinkedIn"></iframe>
</div>

#### Accuracy

So far the simulation has had only basic numerical checks against theory: each test below uses a case simple enough that physics gives the exact answer. It has not yet been compared with real tissue. Validation on ex vivo tissue is planned.

- Stretch or squeeze a soft block: the force it pushes back with matches the uniaxial solution of the neo-Hookean model {% cite sifakis2012fem --file references %} within 1%.
- Cut a hanging bar: after 2 s the loose piece is within 0.7% of free fall (½gt²), so a cut fully separates the material.
- A known gap: a bar sagging under its own weight bends 3–10% more than large-deflection beam theory {% cite wang1981heavy --file references %}.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/accuracy_overview.png" title="Simulation against theory" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Dots: simulation. Orange line: theory. Left: force in a block that is squeezed (below 1.0) or stretched (above 1.0). Right: how far the end of the bar has dropped.</div>
    </div>
</div>

#### References

<div class="publications">

{% bibliography --cited --group_by none %}
{% bibliography --file references --cited --group_by none %}

</div>
