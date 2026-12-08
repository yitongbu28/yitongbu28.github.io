---
layout: post
title: Functional Modeling
description: Black Box Models and Functional Analysis
image: assets/images/black-box-model.png
nav-menu: true
show_tile: true
order: 4
---


<h2>Overview</h2>

<p>
Functional modeling was conducted to investigate
how energy, material, and signal flows change
with the introduction of an accessible QR code
holder. Both the existing manual scanning process
and the proposed assisted scanning process were
analyzed to identify the essential product functions.
</p>

<hr class="major" />

<h2>01. Black Box Model</h2>

<p>
The black box model defines the overall system
function and identifies the inputs and outputs
without specifying the internal design or mechanism.
The primary function remains the same before and
after introducing the QR code holder:
</p>

<blockquote>
Present the QR code to the garage reader.
</blockquote>

<span class="image fit">
    <img src="{{ '/assets/images/black-box-model.png' | relative_url }}"
         alt="Before and after black box models" />
</span>

<p style="text-align: center; font-size: 0.85em;">
Figure 1. Comparison of black box models before
and after introducing the QR code holder.
</p>

<div class="row">
    <div class="6u 12u$(small)">
        <h3>Before Design</h3>
        <p>
        The driver manually presents the QR code
        to the garage reader through arm extension
        and body leaning.
        </p>

        <h4>Inputs</h4>
        <ul>
            <li>Human energy from arm extension
                and body leaning</li>
            <li>QR code</li>
            <li>Driver's hand</li>
        </ul>

        <h4>Outputs</h4>
        <ul>
            <li>Human energy</li>
            <li>Positioned QR code and human hand</li>
            <li>External garage system feedback</li>
        </ul>
    </div>

    <div class="6u$ 12u$(small)">
        <h3>After Design</h3>
        <p>
        The driver operates the QR code holder
        through gripping, extending, and positioning
        the tool to present the QR code to the reader.
        </p>

        <h4>Inputs</h4>
        <ul>
            <li>Human energy from gripping,
                extending, and positioning</li>
            <li>QR code</li>
            <li>QR code holder</li>
            <li>Driver's hand</li>
        </ul>

        <h4>Outputs</h4>
        <ul>
            <li>Mechanical energy</li>
            <li>QR code, holder, and human hand</li>
            <li>External garage system feedback</li>
        </ul>
    </div>
</div>

<hr class="major" />

<h2>02. Functional Model</h2>

<p>
The overall system function was decomposed into
individual subfunctions to establish how the QR code
is secured, positioned, oriented, stabilized,
and presented to the garage reader.
</p>

<h3>Before Design: Manual QR Code Presentation</h3>

<span class="image fit">
    <img src="{{ '/assets/images/QR_Functional_Model_Before.png' | relative_url }}"
         alt="Functional model before introducing the QR code holder" />
</span>

<p style="text-align: center; font-size: 0.85em;">
Figure 2. Functional model of the existing
manual QR code presentation process.
</p>

<p>
Before introducing the QR code holder, human
energy is transmitted directly through the
driver's arm and hand. The driver is responsible
for securing, positioning, orienting, stabilizing,
and presenting the QR code.
</p>

<p>
The reachable scanning distance is therefore
limited by the driver's physical reach and
vehicle positioning.
</p>

<hr />

<h3>After Design: Assisted QR Code Presentation</h3>

<span class="image fit">
    <img src="{{ '/assets/images/QR_Functional_Model_After.png' | relative_url }}"
         alt="Functional model after introducing the QR code holder" />
</span>

<p style="text-align: center; font-size: 0.85em;">
Figure 3. Functional model of the proposed
assisted QR code presentation process.
</p>

<p>
After introducing the QR code holder, the driver's
manual input is transferred through the mechanical
structure of the holder. The tool provides an
additional interface between the driver's hand
and the QR code.
</p>

<p>
The proposed system introduces functions for
coupling the hand and holder, transmitting
mechanical energy, and positioning the QR code
beyond the driver's hand while maintaining
orientation and stability.
</p>

<div class="box">
    <h3>System Boundary</h3>
    <p>
    Reading the QR code and indicating access
    status are functions performed by the external
    garage system. The reader's audible feedback
    and garage gate movement are external responses,
    rather than functions performed by the QR code
    holder itself.
    </p>
</div>

<hr class="major" />

<h2>03. Design Implications</h2>

<div class="row">

    <div class="6u 12u$(small)">
        <h3>
            <span class="icon fa-arrows-h"></span>
            Extended Reach
        </h3>
        <p>
        Enable QR code positioning beyond the
        driver's natural reaching distance.
        </p>
    </div>

    <div class="6u$ 12u$(small)">
        <h3>
            <span class="icon fa-cogs"></span>
            Energy Transmission
        </h3>
        <p>
        Transfer the driver's manual input through
        the mechanical structure of the holder.
        </p>
    </div>

    <div class="6u 12u$(small)">
        <h3>
            <span class="icon fa-crosshairs"></span>
            Stable Positioning
        </h3>
        <p>
        Maintain controlled QR code orientation
        and stability during presentation.
        </p>
    </div>

    <div class="6u$ 12u$(small)">
        <h3>
            <span class="icon fa-hand-paper-o"></span>
            Reduced Physical Effort
        </h3>
        <p>
        Reduce reliance on awkward arm extension
        and body leaning during garage access.
        </p>
    </div>

</div>

<hr class="major" />

<h2>Conclusion</h2>

<p>
The functional models establish the essential
functions of the proposed QR code holder while
maintaining the original system objective.
The analysis provides a foundation for concept
generation and the subsequent development
of the mechanical design.
</p>

