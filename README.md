# ANSYS Impact Analysis of Aluminum Pipe on Fixed Column

## Project Overview

This project investigates the impact behavior of an aluminum pipe striking a fixed steel column using ANSYS Explicit Dynamics. The study focuses on deformation and plastic strain development under blast-induced high-speed impact conditions.

## Problem Statement

Perform the impact analysis of an aluminum pipe impacting a fixed column.

### Input Parameters

- Initial Velocity: 310 m/s
- Analysis Time: 1 ms
- Pipe Material: Aluminum Alloy NL
- Column Material: Structural Steel
- Failure Criterion: Plastic Strain > 80%
- Analysis Type: Explicit Dynamics

## Boundary Conditions

- Column fixed in all degrees of freedom.
- Initial velocity applied to aluminum pipe.
- Body interaction contact defined between pipe and column.

## Objectives

- Determine total deformation.
- Evaluate equivalent plastic strain.
- Study impact-induced structural response.
- Observe material behavior under extreme loading.

## Software Used

- ANSYS Workbench 2025 R2 Student
- Explicit Dynamics (AUTODYN)

## Methodology

1. Create pipe and column geometry.
2. Assign nonlinear material properties.
3. Define contact interaction.
4. Fix the column.
5. Apply initial velocity of 310 m/s to the pipe.
6. Generate finite element mesh.
7. Solve for 1 ms using Explicit Dynamics.
8. Evaluate deformation and plastic strain results.

## Results

### Total Deformation
- Maximum deformation ≈ 0.082 m (81.98 mm)
- Severe localized deformation observed in impact zone.

### Equivalent Plastic Strain
- Maximum equivalent plastic strain ≈ 0.635
- Plastic strain concentrated around the contact region.
- Failure limit of 0.80 was not reached during simulation.

### Structural Response
- Significant plastic collapse of the aluminum pipe.
- Steel column remained comparatively rigid.
- Energy absorbed primarily through plastic deformation of the pipe.

## Files Included

- AK IMPACT ANALYSIS.wbpj
- VID AK IMPACT.mp4
- Result screenshots
- Explicit Dynamics simulation data

## Applications

- Blast impact studies
- Crashworthiness evaluation
- Protective structure design
- Defense and aerospace engineering
- High strain-rate material behavior analysis

## Author

AravinthKrishna G P  
M.E Engineering Design  
College of Engineering Guindy, Anna University
