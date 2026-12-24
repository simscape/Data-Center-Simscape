# Data Center Design with Simscape

[![View Data Center Design with Simscape on File Exchange](https://www.mathworks.com/matlabcentral/images/matlab-file-exchange.svg)](https://mathworks.com/matlabcentral/fileexchange/184137-data-center-design-with-simscape?s_tid=prof_contriblnk)

[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=simscape/Data-Center-Simscape)

Simulate data center design with Simscape, from server chips and GPU racks to data
center cooling and power delivery, for liquid-cooled and air-cooled facilities. This
project provides MATLAB live scripts and Simulink composite library blocks for power
distribution units (PDUs), cooling distribution units (CDUs), chillers, and power
electronics that use Simscape Fluids and Simscape Electrical. On the thermal side, 
you size the cooling system over a full year of local weather, find control settings 
that achieve a low power usage effectiveness (PUE), and evaluate server and aisle 
temperatures. On the electrical side, you design the control of a double-conversion
uninterruptible power supply (UPS), evaluate a solid-state transformer (SST) for GPU
racks, and assess power delivery stability under weak grid conditions.

**Contents:** [What You Can Do](#what-you-can-do-with-this-project) | [Workflows](#workflows) |
[Component Library](#data-center-component-library) | [Who It Is For](#who-this-project-is-for) |
[Requirements](#requirements) | [Get Started](#get-started) |
[FAQ](#frequently-asked-questions) | [Related Projects](#related-projects)

<table>
  <tr>
    <td class="image-column" width=400><img src="Overview/Images/docImageHyperscaleSSTdesign01.png" alt="SST"></td>
    <td class="image-column" width=400><img src="Overview/Images/docImageStabilityAssessment01.png" alt="Stability"></td>
    <td class="image-column" width=400><img src="Overview/Images/docImageSizeCoolingSystem01.png" alt="Energy"></td>
  </tr>
</table>

## What You Can Do with This Project

- **Build a data center plant model.** Combine PDU racks and a CDU into scalable
  assemblies, and parameterize them from GPU, CPU, and CDU data sheets.
- **Size the cooling system.** To size the chiller, cooling tower, pumps, and 
  the room heating, ventilation, and air conditioning (HVAC) system, simulate 
  a full year of local weather and solar load.
- **Minimize the PUE.** Run a full-factorial sweep of design and control settings, 
  and choose the option with the lowest PUE that keeps temperatures below the limits.
- **Evaluate air-cooled layouts.** Simulate the server and aisle temperatures of racks
  with different utilizations and fan control.
- **Design UPS control.** Validate a double-conversion UPS against IEC 62040-3 and the
  Information Technology Industry Council (ITIC) curve for ride-through, loss of mains, 
  and N+1 redundancy.
- **Assess power delivery stability.** Study how firmware faults, weak grids, and UPS
  degradation affect a data center power network that serves thousands of GPUs.

## Workflows

The workflows start with a data center plant model, and then analyze its thermal and
electrical behavior. The composite library blocks let you choose the model fidelity
that suits each analysis.

1. **Create the plant model.** Parameterize the PDU and CDU assemblies and scale them to
   the data center rating.
2. **Analyze the thermal system.** Size the cooling system, minimize the PUE, design the
   temperature controller, and evaluate air-cooled layouts.
3. **Analyze the electrical system.** Design the UPS control, evaluate SST power
   delivery, and assess the stability of the power delivery network.

<table>
  <tr>
    <td class="image-column" width=600><img src="Overview/Images/docImageHyperscaleSSTdesign02.png" alt="SST"></td>
    <td class="image-column" width=600><img src="Overview/Images/docImageStabilityAssessment02.png" alt="SST"></td>
  </tr>
</table>

<table>
  <tr>
    <td class="image-column" width=1200><img src="Overview/Images/docImageDesignTemperatureController02.png" alt="HVAC"></td>
  </tr>
</table>

<details>
<summary><h2>Expand to Learn More</h2></summary>

### [Create a Liquid-Cooled Data Center Design Model](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/CreatePlantModels/CreateLiquidCooledDataCenterExample.m)

A large data center is a collection of PDU+CDU assembly units, in which several PDU
racks share one CDU. Choose the PDU + CDU Assembly (LUT) block for long-duration
analysis of large systems, or the thermal liquid (TL) and TL-TL variants for more detail. 
Specify the IT tray, GPU, and CPU parameters from the component data sheets. Specify 
the CDU flow rate, heat exchange capacity, pump efficiency, and pressure drop from the 
supplier data. Then, to estimate how many assemblies the data center rating requires, 
use `getPDUCountForRating`.

### [Size a Data Center Cooling System for a Full Year](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Thermal/SizeDataCenterCoolingSystemExample.m)

This workflow places a 1 MW liquid-cooled data center in a modeled room with walls,
windows, a floor, and a roof. A chiller, a cooling tower, and room HVAC remove the
heat. You specify the room construction, the chiller coefficient of performance (COP), 
the pump and HVAC efficiencies, the cooling tower parameters, and the geographical 
location. The location sets the yearly ambient temperature and solar load. The simulation
logs the power of each subsystem over the year, computes the PUE, and estimates the
cooling system size.

### [Estimate the PUE for Different Design Parameters](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Thermal/EstimatePUEforDesignParametersExample.m)

This workflow reuses the model from the cooling system sizing workflow and simulates
one or more weeks at a selected location. You specify the room set-point temperature,
chiller COP, pump efficiency, cooling tower fan power ratio, and HVAC on/off state.
The workflow runs a full-factorial sweep of these parameters, computes weekly
averages, and selects the design option with the lowest PUE that keeps the room
temperature below the limit.

### [Design a Temperature Controller for a Liquid-Cooled Data Center](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Thermal/DesignTemperatureControllerExample.m)

This workflow models a 6 MW liquid-cooled data center with the PDU + CDU Assembly (TL)
block, a chiller, a cooling tower, and pumps. The CDU control sets the pump speed from
the server chip temperature, and a PID controller sets the number of pumps. A PI
controller regulates the chiller outlet temperature, and a step controller drives the
condenser-side pump. A full-factorial sweep of the control parameters finds the
settings that keep the server temperature below its limit with a low PUE.

### [Evaluate the Temperature Profile of an Air-Cooled Data Center](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Thermal/EvaluateAirCooledDataCenterTemperatureExample.m)

This workflow builds a 500 kW air-cooled data center from four Air Cooled PDU Assembly
blocks, each with its own server utilization and fan speed. The racks sit in a room
with an internal air volume and room HVAC. You specify the room dimensions, set-point
temperature, HVAC efficiency, fan control temperature range, and ambient conditions.
The simulation shows how the server and aisle temperatures change over time and
estimates the total electrical power consumption.

### [Design UPS Control for a Data Center](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Electrical/UPSControlDesign.m)

A double-conversion UPS converts grid AC to an 800 V DC bus and then back to 480 V AC,
so the IT load stays powered without transfer time. The model has three 5 MW UPS
modules with an active front-end (AFE) rectifier, a battery, an inverter, and a backup
generator. Five cases cover normal operation, low-voltage ride-through (LVRT) for different
grid codes, battery ride-through, loss of mains, and parallel operation with N+1
redundancy. The workflow checks the results against IEC 62040-3 classification
VFI-SS-111 and the ITIC curve.

### [Design Solid State Transformer Power Delivery for a Hyperscale Data Center](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Electrical/HyperscaleSSTDesign.m)

An SST with a cascaded H-bridge (CHB) to dual active bridge (DAB) topology steps
13.8 kV medium-voltage AC down to 800 V DC without a 60 Hz transformer. The 800 V DC
bus feeds two GPU racks that run training and inference workloads, each with a hybrid
supercapacitor and battery backup unit (BBU). Six cases simulate mixed workloads,
synchronized load steps, load shedding, an unbalanced ramp, a rack breaker trip, and
grid LVRT.

### [Assess the Power Delivery Stability of a Data Center](https://viewer.mathworks.com/addons/184137/25.2.8/files/Workflow/Electrical/StabilityAssessment.m)

The model represents an 8 MW data center with 400 power factor correction (PFC) units 
of 20 kW each. The utility grid feeds the data center through a double-conversion UPS, 
and the PFC units supply 5184 GPUs that run a large language model (LLM) training 
workload. Four cases run in parallel: degraded PFC controller gains, UPS bypass with 
a weak grid, a short-circuit ratio sweep, and a weakened UPS rectifier controller. 
Analytical predictions of the PFC voltage loop, a stability map, and a Nyquist-based 
admittance scan frame the simulation results.

</details>

## Data Center Component Library

The project includes custom Simscape components for data center modeling, from the
server chip to the facility. To open the library, open the Simulink Library Browser
and select **Simscape Custom Components**. Each component has documentation and a
test harness in its folder under `Components`. For the full list, see
`Overview/ListOfComponents.html`.

- **Assemblies:** PDU + CDU Assembly (LUT), PDU + CDU Assembly (TL), PDU + CDU Assembly
  (TL-TL), and Air Cooled PDU Assembly
- **PDU:** Server Chip, Server Tray, Server Tray (TL), PDU Racks, PDU Racks (TL), and
  Cold Plate
- **CDU and air cooling:** CDU (LUT), CDU (TL), CDU (TL) Detailed, and Rack Air Cooling
- **Facilities and power electronics:** Chiller, CHB Module (Average Model), CHB Phase
  Leg (Average Model), DAB Generalized Average Model, PSU PFC Stage (Average Model),
  and Compute Profile Source (LLM Workload Generator)
- **Utilities:** Flow Multiplier and Thermal Multiplier, which scale racks into
  large data center sectors
- **Supporting libraries:** building energy management blocks for rooms, walls, solar
  radiation, and HVAC, a vanadium redox flow battery, and solar, wind, and generator
  plants

## Who This Project Is For

- Data center thermal and cooling engineers who size chillers, cooling towers, and CDUs
- Facility and energy engineers who reduce the PUE of data centers
- Power electronics and electrical engineers who design UPS and SST power delivery
- Grid integration engineers who assess the stability of large data center loads
- Researchers and educators who study data center energy and power systems

## Requirements

- [MATLAB](https://www.mathworks.com/products/matlab.html) R2025b or a later release.
- [Simulink](https://www.mathworks.com/products/simulink.html).
- [Simscape](https://www.mathworks.com/products/simscape.html).
- [Simscape Electrical](https://www.mathworks.com/products/simscape-electrical.html).
- [Simscape Fluids](https://www.mathworks.com/products/simscape-fluids.html).
- For a few workflows, you might also need one or more of these products: [Stateflow](https://www.mathworks.com/products/stateflow.html), 
[Control System Toolbox](https://www.mathworks.com/products/control.html), 
[Simulink Control Design](https://www.mathworks.com/products/simcontrol.html), 
[System Identification Toolbox](https://www.mathworks.com/products/sysid.html).

## Get Started

1. Clone the repository:
   `git clone https://github.com/simscape/Data-Center-Simscape.git`
2. In MATLAB, open the project file `DataCenterDesignSimscape.prj`.
3. To see all the workflows, open the overview page
   `Overview/projectDocumentationPage.html`. 

## Frequently Asked Questions

### How Do I Calculate the PUE of a Data Center?

<details>
<summary>See Answer</summary>

Run the Size Data Center Cooling System workflow. The Simscape model computes PUE as
total facility energy divided by IT equipment energy, including the chiller, cooling
tower, pumps, and room HVAC. It reports the PUE over a full year of local weather.

</details>

### How Do I Size the Chiller and Cooling Tower for Data Center Cooling?

<details>
<summary>See Answer</summary>

Run the Size Data Center Cooling System workflow. The Simscape model places the data
center in a room at your geographical location and simulates a full year of ambient
temperature and solar load. It logs the power of the chiller, cooling tower, pumps,
and HVAC, and estimates the cooling system size that the data center needs.

</details>

### How Do I Find Cooling Control Settings That Lower the PUE?

<details>
<summary>See Answer</summary>

Run a full-factorial parameter sweep with the Estimate Power Usage Effectiveness for
Different Design Parameters workflow or the Design Temperature Controller for Data
Center workflow. Each workflow simulates every case with the Simscape model and selects
the one with the lowest PUE that keeps the room or server temperature below the
limit.

</details>

### How Do I Validate UPS Control Design Against IEC 62040-3 and the ITIC Curve?

<details>
<summary>See Answer</summary>

Run the Design UPS Control for Data Center workflow. The Simscape model of a
double-conversion UPS simulates normal operation, low-voltage ride-through, battery
ride-through, loss of mains, and N+1 redundancy. The workflow checks the output
voltage against IEC 62040-3 classification VFI-SS-111 and the ITIC curve.

</details>

### How Do I Model Solid State Transformer Power Delivery for GPU Racks?

<details>
<summary>See Answer</summary>

Run the Design Solid State Transformer Power Delivery for Hyperscale Data Center
workflow. The Simscape model steps 13.8 kV AC down to an 800 V DC bus through a
cascaded H-bridge and dual active bridge SST. It simulates GPU training and inference
workloads, rack breaker trips, and grid LVRT with a hybrid battery backup unit.

</details>

### How Do Weak Grids and Firmware Faults Affect Power Delivery Stability?

<details>
<summary>See Answer</summary>

Weak grids and degraded PFC firmware gains might turn normal GPU load fluctuations into
resonance on the data center power network. To study these effects, run the Stability
Assessment of Data Center Power Delivery workflow. The Simscape model of an 8 MW data
center simulates degraded PFC gains, UPS bypass with a weak grid, a short-circuit
ratio sweep, and a weakened UPS rectifier. A Nyquist-based admittance scan shows
the stability limits.

</details>

## Related Projects

- [Video: Data Center Simulation and Analysis with Simulink and Simscape Electrical](https://mathworks.com/videos/data-center-simulation-and-analysis-with-simulink-and-simscape-electrical-1797518671692.html)
- [Power Converter Circuit and Control Design with Simscape](https://mathworks.com/matlabcentral/fileexchange/131783-power-converter-circuit-and-control-design-with-simscape?s_tid=prof_contriblnk)
- [Microgrid Design with Simscape](https://mathworks.com/matlabcentral/fileexchange/123865-microgrid-design-with-simscape?s_tid=prof_contriblnk)
- [Building Energy Management with Simscape](https://mathworks.com/matlabcentral/fileexchange/175604-building-energy-management-system-with-simscape?s_tid=prof_contriblnk)
- [Data Center Cooling](https://mathworks.com/help/hydro/ug/data-center-cooling.html) in Simscape Fluids product documentation.

Copyright 2025 - 2026 The MathWorks, Inc.
