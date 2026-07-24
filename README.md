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

---

## Safety Reminder

Always obtain authorization before accessing or modifying CCTV systems. Follow site policies and applicable laws.
