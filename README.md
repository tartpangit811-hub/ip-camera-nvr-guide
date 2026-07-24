

# IP Camera and NVR Complete Technician Guide

## Table of Contents

1. Introduction
2. Required Tools
3. CCTV Fundamentals
4. Network Basics
5. RJ45 Standards (T568A/T568B)
6. PoE Technology
7. IP Addressing
8. NVR Configuration
9. IP Camera Configuration
10. Camera Activation
11. Camera Discovery Tools
12. Adding Cameras to NVR
13. HDD Installation and Initialization
14. Recording Configuration
15. Motion Detection Setup
16. Remote Viewing Setup
17. Mobile App Setup
18. User Management
19. Backup Procedures
20. Troubleshooting Guide
21. Installation Checklist
22. Preventive Maintenance
23. Structured Cabling Basics
24. Fiber Optics Basics
25. FDAS Basics
26. FAQ

---
---

## Network Diagrams and Topologies

### Basic PoE IP Camera System

This diagram shows a basic IP Camera, PoE Switch, Router, and NVR setup.

![Basic PoE IP Camera System](0d8ae1ae-d7c2-4cae-ab77-8ce1ef9230aa.png)
## Know Your Equipment

### Router

Purpose:
- Provides internet access
- Acts as the network gateway
- Assigns IP addresses through DHCP

Common Ports:
- WAN Port
- LAN Ports

### PoE Switch

Purpose:
- Sends data and power through a single Ethernet cable
- Connects IP cameras to the network

Common Ports:
- PoE Ports
- Uplink Port

### Network Video Recorder (NVR)

Purpose:
- Records camera footage
- Provides playback and backup
- Allows remote viewing

Common Ports:
- LAN Port
- HDMI Port
- VGA Port
- USB Port

### IP Camera

Purpose:
- Captures video
- Sends video over the network
- Supports motion detection

Common Connections:
- RJ45 Network Port
- DC Power Port (non-PoE models)
## Required Tools
## Complete IP Camera Installation Process

### Step 1: Site Survey and Planning

- Determine camera locations
- Identify blind spots
- Check cable routes

### Step 2: Install Network Cables

- Use CAT5e or CAT6 cable
- Follow proper cable management
- Label both cable ends

### Step 3: Install IP Cameras

- Mount securely
- Adjust viewing angle
- Protect outdoor cameras from weather

### Step 4: Install PoE Switch

- Connect power
- Connect cameras
- Verify PoE indicators

### Step 5: Install NVR

- Connect to switch
- Install HDD
- Connect monitor

### Step 6: Configure IP Addresses

- Check camera IPs
- Avoid IP conflicts
- Verify network communication

### Step 7: Add Cameras to NVR

- Search cameras
- Add devices
- Verify live view

### Step 8: Configure Recording

- Set recording schedule
- Enable motion detection
- Configure storage

### Step 9: Test System

- Live view test
- Playback test
- Motion detection test

### Step 10: Final Documentation

- Record IP addresses
- Record passwords
- Save network diagram
### Hand Tools

* RJ45 Crimping Tool
* Wire Stripper
* Screwdriver Set
* Punch Down Tool
* Side Cutter

### Testing Tools

* LAN Tester
* Multimeter
* Tone Generator and Probe
* Network Cable Certifier (optional)

### Installation Materials

* CAT5e/CAT6 Cable
* RJ45 Connectors
* Cable Ties
* PVC Conduit
* Junction Boxes

---

## CCTV Fundamentals

### Main Components

1. IP Camera
2. NVR (Network Video Recorder)
3. Network Switch / PoE Switch
4. Router
5. Hard Disk Drive (HDD)
6. Mobile Viewing Application

### Typical System Layout

Internet
↓
Router
↓
Switch / PoE Switch
↓
NVR
↓
IP Cameras

---

## Network Basics

### Example Addressing Plan

Router/Gateway : 192.168.1.1

NVR : 192.168.1.100

Camera 1 : 192.168.1.101

Camera 2 : 192.168.1.102

Subnet Mask : 255.255.255.0

DNS : 8.8.8.8

### Common Errors

* Duplicate IP Address
* Wrong Gateway
* Wrong Subnet Mask
* Faulty Cable Termination
* Incorrect Camera Password

---

## RJ45 Standard T568B

1. White-Orange
2. Orange
3. White-Green
4. Blue
5. White-Blue
6. Green
7. White-Brown
8. Brown

### Maximum Recommended UTP Length

100 meters

* 90m Permanent Link
* 10m Patch Cord Allowance
# IP Camera and NVR Complete Setup Guide

## Overview

This guide provides a basic reference for installing, configuring, and troubleshooting IP Cameras and NVR systems.

---

## Network Planning

Example:

* Router/Gateway: 192.168.1.1
* NVR: 192.168.1.100
* Camera 1: 192.168.1.101
* Camera 2: 192.168.1.102
* Subnet Mask: 255.255.255.0
* DNS: 8.8.8.8

---

## Physical Installation

### PoE NVR

1. Connect NVR to Router.
2. Connect IP Cameras to PoE ports.
3. Power on the NVR.

### Non-PoE System

1. Connect cameras to PoE Switch.
2. Connect PoE Switch to Router/NVR.
3. Verify link lights.

---

## NVR Network Configuration

Network Settings:

* IP Address: 192.168.1.100
* Subnet Mask: 255.255.255.0
* Gateway: 192.168.1.1
* DNS: 8.8.8.8

Save settings and reboot if required.

---

## Camera Configuration

Assign a unique IP address to each camera.

Example:

* Camera 1: 192.168.1.101
* Camera 2: 192.168.1.102

Avoid duplicate IP addresses.

---

## Connectivity Testing

From a PC:

ping 192.168.1.100

ping 192.168.1.101

ping 192.168.1.102

Successful replies indicate network communication.

---

## Adding Cameras to NVR

Camera Management:

1. Add Camera
2. Enter IP Address
3. Enter Username
4. Enter Password
5. Verify Status = Online

---

## Recording Configuration

1. Detect HDD
2. Initialize HDD
3. Configure Recording Mode:

   * Continuous
   * Motion Detection
   * Scheduled Recording

---

## Remote Viewing

Enable Platform Access / P2P.

Examples:

* Hik-Connect
* DMSS
* EZView

Scan the QR code and add the device to the mobile application.

---

## RJ45 T568B Standard

1. White-Orange
2. Orange
3. White-Green
4. Blue
5. White-Blue
6. Green
7. White-Brown
8. Brown

---

## Troubleshooting

### Camera Offline

* Check PoE Power
* Check Cable
* Check IP Address
* Check Password
* Check Network Connectivity

### No Video

* Verify Camera Status
* Verify NVR Channel
* Check Recording Settings

### Remote Access Failure

* Verify Internet Connection
* Verify Gateway
* Verify DNS
* Verify P2P Status

---

## Technician Checklist

* NVR Online
* HDD Healthy
* Cameras Online
* Recording Active
* Correct Time and Date
* Remote Access Working
* Network Tested
* Backup Completed
### Required Tools

- RJ45 Crimping Tool
- LAN Cable Tester
- Punch Down Tool
- Screwdrivers
- Drill Machine
- Laptop for Configuration
- Network Scanner Software

### Safety Reminders

- Turn off power before wiring
- Use proper PPE when drilling
- Secure cables properly
- Follow local electrical codes
---

## Safety Reminder

Always obtain authorization before accessing or modifying CCTV systems. Follow site policies and applicable laws.
