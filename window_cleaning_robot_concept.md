# Autonomous Window Cleaning Robot with Articulated Variable-Radius Cleaning Arm

## Overview

This project describes a window-mounted autonomous cleaning robot that remains anchored to glass using magnetic or suction coupling while performing cleaning via a centrally mounted articulated arm.

Instead of relying on full-body traversal across the glass surface, the system uses a variable-radius cleaning mechanism combined with visual feedback to reduce unnecessary movement and improve cleaning efficiency.

---

## Core Concept

The robot separates functionality into two layers:

- Mobility layer: positions the robot on the glass surface
- Manipulation layer: performs cleaning using an articulated arm

The cleaning arm defines a dynamic reach zone, allowing the robot to clean large areas without continuous repositioning of the chassis.

---

## System Architecture

### 1. Anchoring System
- Magnetic or vacuum suction adhesion
- Maintains stable attachment to vertical glass surfaces
- Must resist dynamic forces from arm motion and fluid movement

### 2. Mobility System
- Differential drive or tracked movement
- Used for coarse repositioning across the window
- Moves only when arm reach is insufficient

### 3. Articulated Cleaning Arm
- Rotation at base joint
- Extension or bending mechanism (variable reach)
- End effector with rotating cleaning pad

### 4. End Effector
- Rotating microfiber pad
- Spring-loaded compliance mechanism
- Optional edge scraper

### 5. Fluid Delivery System
- Internal reservoir
- Pump-based fluid delivery
- Tubing routed through arm

### 6. Sensor System
- Camera (mapping + inspection)
- Edge detection sensors
- IMU
- Motor encoders

### 7. Control System
- Closed-loop feedback
- Coverage planning
- Re-clean verification

---

## Workflow

1. Map window boundaries
2. Divide into reachable zones
3. Clean via arm sweeps
4. Verify via camera
5. Re-clean dirty regions
6. Reposition only when needed

---

## Key Innovation

- Variable-radius cleaning via articulated arm
- Separation of macro movement and micro cleaning
- Vision-based verification loop

---

## Constraints

- Adhesion must exceed dynamic arm torque
- Fluid routing reliability
- Mechanical complexity of joints
- Power consumption management

---

## Summary

A robotic system that reduces full-surface traversal by replacing it with an articulated cleaning reach system combined with feedback-based cleaning verification.
