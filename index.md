---
layout: default
---

[Announcements](#announcements) · [Schedule](#schedule) · [Assignments](#assignments) · [Project](#project) · [Evaluation](#evaluation) · [Materials](#materials)

## Announcements

- Welcome to E3 384. The first class is on 11/Jan/2027 at 12noon in CR-137 (Ground Floor, ESE, IISc).

## Course information

- **Instructor:** Viveka Konandur Rajanna ([krviveka@iisc.ac.in](mailto:krviveka@iisc.ac.in))
- **Class timings:** Monday and Wednesday, 12:00 to 1:00 pm (may change; see Announcements)
- **Venue:** CR-137 (Ground Floor, ESE, IISc)
- **Office hours:** TBA (Schedule being finalized)
- **Teaching team:** Soumya
- **Prerequisite:** E0 284 Digital VLSI Circuits, or equivalent

## About the course

E3 384 is the advanced follow-on to E0 284 (2:1): Digital VLSI Circuits. The first six weeks cover memory design: SRAM, DRAM, embedded DRAM, and content-addressable memory. The remaining weeks cover energy-efficient logic and system methods, from near-threshold design to power management and compute-in-memory. A Cadence project on GPDK45 runs through the term and ends in a presentation and report. There is **no final exam**.

By the end of the course, you will be able to:

- Design an SRAM cell and its assist circuits for a target minimum operating voltage, and quantify yield with Monte Carlo analysis.
- Compare SRAM, DRAM, and gain-cell embedded DRAM on energy, retention, density, and refresh cost for a given application.
- Break down the energy of a digital block and find its minimum-energy operating point.
- Design and verify logic that works at near-threshold and subthreshold supply voltages under process, voltage, and temperature variation.
- Choose and size the right power-management technique (body bias, voltage and frequency scaling, clock and power gating) for a given workload.
- Plan the test and characterization of a low-voltage design, including Vmin and energy measurement.

## Schedule (tentative)

| Week | Topic | Due and events |
|------|-------|----------------|
| 1 | **Memory overview and primer.** Memory hierarchy and where energy goes; density scaling; leakage, variability and Monte Carlo analysis | A1 released; project announced |
| 2 | **SRAM fundamentals.** 6T, 8T and 10T cells; read, hold and write margins; statistical yield | |
| 3 | **Low-voltage SRAM.** Read and write assist techniques; Vmin limits; read-decoupled cells | A1 due; A2 released; project briefs released |
| 4 | **SRAM periphery, leakage and retention.** Sensing and bitline leakage; data-retention voltage; sleep and retention modes | Teams and briefs fixed |
| 5 | **DRAM.** 1T1C operation; sensing; retention and refresh energy; low-voltage DRAM; 3D stacking and high-bandwidth memory | A2 due |
| 6 | **Embedded DRAM, CAM and memory test.** Gain cells; CAM and TCAM; memory test, repair and error correction | Midterm exam; project proposal due |
| 7 | **Energy fundamentals and technology.** Switching, short-circuit and leakage energy; energy-delay metrics; minimum-energy point; variation and ageing | A3 released |
| 8 | **Subthreshold and near-threshold logic I.** Device behaviour below and near threshold; gate sizing; minimum-energy design | |
| 9 | **Near-threshold logic II.** Delay variability and statistical timing; low-voltage library characterisation; level shifters; multi-voltage design | A3 due; A4 released; project midpoint review |
| 10 | **Adaptive techniques.** Dynamic and adaptive voltage and frequency scaling; timing-error detection and correction; on-chip monitors; body biasing in brief | |
| 11 | **Power management.** Power gating and retention flops; clock gating; power domains and isolation | A4 due |
| 12 | **Compute-in-memory.** Principle and taxonomy; current, charge and time-domain schemes; digital compute-in-memory; readout circuits | Draft paper due |
| 13 | **Implementation, test and characterisation.** Switching-activity optimisation; interconnect and clock-network energy; low-voltage test; shmoo and energy measurement | Peer reviews due |
| 14 | **Project presentations.** | Final paper and design files due |

The midterm is tentatively on 10 or 11 February 2027. The date will be confirmed in Announcements.

## Assignments

Four simulation assignments on Virtuoso and Spectre with GPDK45. Each runs for two weeks and feeds into the project.

| No. | Topic | Released | Due |
|-----|-------|----------|-----|
| A1 | SRAM cell stability | Week 1 | Week 3 |
| A2 | Assist and retention | Week 3 | Week 5 |
| A3 | Energy versus supply voltage | Week 7 | Week 9 |
| A4 | Near-threshold variability | Week 9 | Week 11 |

Submission instructions and the late policy: TBA.


## Project

The project will be done in teams of two, each working on one research brief. Each brief states a baseline from the literature, a gap, and target figures of merit.

<!--
Teams of two take one research brief and write a 6-page paper in IEEE conference format (five pages of content, one page of references) based on GPDK45 results. Each brief states a baseline from the literature, a gap, and target figures of merit. The strongest papers will be revised after the course for submission to ISCAS 2028.

Project themes:

- Low-voltage SRAM: assist circuits and Vmin reduction
- Gain-cell embedded DRAM: retention and refresh energy
- Compute-in-memory: bit cells and readout circuits
- Content-addressable memory (TCAM): search energy and in-memory search
- On-chip process and variation monitors
- Near-threshold datapaths with adaptive voltage scaling or timing-error detection
- Power gating with retention and break-even time

| Week | Milestone |
|------|-----------|
| 1 | Project announced, with example topics |
| 3 | Research briefs and rubric released |
| 4 | Teams and briefs fixed |
| 6 | One-page proposal |
| 9 | Midpoint review: working core circuit and first results |
| 12 | Draft paper |
| 13 | Peer reviews: each student reviews two draft papers |
| 14 | Talk, final paper and design files |
-->
## Evaluation (tentative)

| Component | Weight | When |
|-----------|--------|------|
| Course project | 45% | Proposal (5%) week 6, midpoint (10%) week 9, final paper and talk (30%) week 14 |
| Assignments A1 to A4 | 20% | 5% each; due weeks 3, 5, 9, 11 |
| Midterm exam | 20% | Week 6; covers the memory module, weeks 1 to 5 |
| Peer review papers | 15% | Week 13 |

## Materials

Slides and notes will be posted on Teams.
You will be added to the course's Microsoft Teams after SAP approval.
