# SHT40 Sensor Breakout Board
<p align="center">
  <img src="images/pcb-3d-top.png" height="250">
  <img src="images/pcb-3d-bottom.png" height="250">
</p>

## Overview

Custom SHT40 temperature and humidity sensor breakout board designed in KiCad for environmental monitoring.

## Hardware Features

* SHT40 temperature and humidity sensor
* AP2112K-3.3 voltage regulator
* BSS138 MOSFET-based bidirectional I2C level shifting
* 5 V and 3.3 V I2C interfaces
* Dual Qwiic connectors and 4-pin header
* Configurable I2C pull-up resistors
* Solder jumper for regulator output connection

## PCB Specifications

| Parameter | Specification |
|---|---|
| PCB layers | 2 |
| PCB thickness | 1.6 mm |
| Input voltage | 5 V / 3.3 V via Qwiic (jumper dependent) |
| Operating voltage | 3.3 V |
| Design software | KiCad |

## PCB Layout

<p align="center">
  <img src="images/pcb-layout.png" width="80%">
</p>

## Schematic

<p align="center">
  <img src="images/schematic.png" width="100%">
</p>
