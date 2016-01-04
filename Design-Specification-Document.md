##Overview
1.  Purpose
2.  Definitions
3.  References
4.  System Architecture
5.  Constraints and Assumptions
6.  Violation Assessment System Design
7.  System Object Model
8.  System Data Model



##Purpose

This document describes the conceptual design of the AVSP Project according
to the document guidelines presented in the IEEE 1016-1998 Recommended Practice for
Software Design Descriptions (SDD).
The SDD shows how the software system will be structured to satisfy the requirements
identified in the software requirements specification. It is a translation of requirements into a
description of the software structure, software components, interfaces and data necessary for
the implementation phase.


##Definitions
* AVSP: Accessibility Violation Sharing Platform
* WCF: Windows Communication Foundation (WCF) is a framework for building service-oriented applications.
* IIS: Internet Information Services is a web server software package designed for Windows Server

##References

IEEE, IEEE Std 1016-1998 Recommended Practice for Software Design Descriptions, 1998-
09-23, The Institute of Electrical and Electronics Engineers, Inc., (IEEE )

##System Architecture

![System Architecture](http://i63.tinypic.com/1624fgi.png).

##Constraints and Assumptions

## Violation Assessment System Design
 
Main Section: Ramp Violation \[2.1\] (Refer to RSD)**

Sub Section: Slope \[2.1.1\] (Refer to RSD)**

| Dynamical Input Name | Type  | Low Severity     | Medium Severity | High Severity  | Critical Severity |
|----------------------|-------|------------------|-----------------|----------------|-------------------|
| Slope                | Float | &gt;=0,083(1/12) | &gt;=0,09(1/11) | &gt;=0,1(1/10) | &gt;=0,11(1/9)    |

Main Section: Ramp Violation \[2.1\] (Refer to RSD)

Sub Section: Width \[2.1.2\] (Refer to RSD)

| Dynamical Input Name | Type    | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|---------|--------------|-----------------|---------------|-------------------|
| Width                | Integer |              | &lt;=890mm      | &lt;=850mm    | &lt;=830mm        |

Main Section: Ramp Violation \[2.1\] (Refer to RSD)

Sub Section: Surface\[2.1.3\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Architectural Violations \[2.2\] (Refer to RSD)

Sub Section: Level differences \[2.2.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Architectural Violations \[2.2\] (Refer to RSD)

Sub Section: Water grating \[2.2.2\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Architectural Violations \[2.2\] (Refer to RSD)

Sub Section: Obstacle \[2.2.3\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Architectural Violations \[2.2\] (Refer to RSD)

Sub Section: Surface \[2.2.4\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Architectural Violations \[2.2\] (Refer to RSD)

Sub Section: Street drain  \[2.2.5\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Street drain         | Float | &gt;=13 mm   | &gt;=14 mm      | &gt;=15 mm    | &gt;=16 mm        |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Employee at Existing BC \[2.3.1\] (Refer to RSD)

| Dynamical Input Name                 | Type    | Low Severity | Medium Severity | High Severity | Critical Severity |
|--------------------------------------|---------|--------------|-----------------|---------------|-------------------|
| Capacity for Employee at Existing BC | Integer |  =1 person   | =2 person       | =3person      | &gt;=4 person     |

Note: User provides missing slot number for disabled people

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Visitor at Existing BC \[2.3.2\] (Refer to RSD)

| Dynamical Input Name                | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|-------------------------------------|-------|--------------|-----------------|---------------|-------------------|
| Capacity for Visitor at Existing BC | Float |              | &lt;=%1.7       | &lt;=%1.3     | &lt;=%1           |


Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Employee at New BC \[2.3.3\] (Refer to RSD)

| Dynamical Input Name              | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|-----------------------------------|-------|--------------|-----------------|---------------|-------------------|
| Capacity for Employee at New BC\[ | Float |              | &lt;=%4         | &lt;=%3       | &lt;=%2           |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Visitor at New BC \[2.3.4\] (Refer to RSD)

| Dynamical Input Name           | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|--------------------------------|-------|--------------|-----------------|---------------|-------------------|
| Capacity for Visitor at New BC | Float |              | &lt;=%4         | &lt;=%3       | &lt;=%2           |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Employee EC \[2.3.5\] (Refer to RSD)

| Dynamical Input Name     | Type    | Low Severity  | Medium Severity | High Severity | Critical Severity |
|--------------------------|---------|---------------|-----------------|---------------|-------------------|
| Capacity for Employee EC | Integer | &gt;=1 person | &gt;=2 person   | &gt;=3person  | &gt;=4 person     |

Note: User provides missing slot number for disabled people

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Visitor at EC \[2.3.6\] (Refer to RSD)

| Dynamical Input Name       | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------------|-------|--------------|-----------------|---------------|-------------------|
| Capacity for Visitor at EC | Float |              | &lt;=%5         | &lt;=%4       | &lt;=%3           |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Employee at RSMP \[2.3.7\] (Refer to RSD)

| Dynamical Input Name          | Type    | Low Severity | Medium Severity | High Severity | Critical Severity |
|-------------------------------|---------|--------------|-----------------|---------------|-------------------|
| Capacity for Employee at RSMP | Integer | =1 person    | =2 person       | =3person      | &gt;=4 person     |

Note: User provides missing slot number for disabled people

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Visitor at RSMP \[2.3.8\] (Refer to RSD)

| Dynamical Input Name         | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|------------------------------|-------|--------------|-----------------|---------------|-------------------|
| Capacity for Visitor at RSMP | Float |              | &lt;=%7         | &lt;=%6       | &lt;=%5           |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Employee at Temple \[2.3.9\] (Refer to RSD)

| Dynamical Input Name            | Type    | Low Severity | Medium Severity | High Severity | Critical Severity |
|---------------------------------|---------|--------------|-----------------|---------------|-------------------|
| Capacity for Employee at Temple | Integer | =1 person    | =2 person       | =3person      | &gt;=4 person     |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Capacity for Visitor at Temple \[2.3.10\] (Refer to RSD)

| Dynamical Input Name           | Type    | Low Severity | Medium Severity | High Severity | Critical Severity |
|--------------------------------|---------|--------------|-----------------|---------------|-------------------|
| Capacity for Visitor at Temple | Integer | =1 person    | =1 person       | =1person      | &gt;=2 person     |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Distance to Main Entrance \[2.3.11\] (Refer to RSD)

| Dynamical Input Name      | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|---------------------------|-------|--------------|-----------------|---------------|-------------------|
| Distance to Main Entrance | Float | &gt;=50 m    | &gt;=60 m       | &gt;=70 m     | &gt;=80 m         |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Distance between Slots \[2.3.12\] (Refer to RSD)

| Dynamical Input Name   | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|------------------------|-------|--------------|-----------------|---------------|-------------------|
| Distance between Slots | Float |              | &lt;=1.1m       | &lt;=1.0m     | &lt;=0.9 m        |

Main Section: Car Parking Area Violations \[2.3\] (Refer to RSD)

Sub Section: Length of SecurityZone \[2.3.13\] (Refer to RSD)

| Dynamical Input Name   | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|------------------------|-------|--------------|-----------------|---------------|-------------------|
| Length of SecurityZone | Float |              | &lt;=1.1m       | &lt;=1.0m     | &lt;=0.9 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[Non Standard Bus \[2.4.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[InnerBED to Facade \[2.4.2\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| InnerBED to Facade   | Float |              | &lt;=2.5 m      | &lt;=2.0 m    | &lt;=1.5 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[InnerBED to Road \[2.4.3\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| InnerBED to Road     | Float |              | &lt;=2.5 m      | &lt;=2.0 m    | &lt;=1.5 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[InnerFED to GreenBelt \[2.4.4\] (Refer to RSD)

| Dynamical Input Name  | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|-----------------------|-------|--------------|-----------------|---------------|-------------------|
| InnerFED to GreenBelt | Float |              | &lt;=1.3 m      | &lt;=1.2 m    | &lt;=1.0 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[InnerFED to GreenBelt \[2.4.4\] (Refer to RSD)

| Dynamical Input Name  | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|-----------------------|-------|--------------|-----------------|---------------|-------------------|
| InnerFED to GreenBelt | Float |              | &lt;=1.3 m      | &lt;=1.2 m    | &lt;=1.0 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: \[Ramp \[2.4.5\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: Ramp Width \[2.4.6\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Ramp Width           | Float |              | &lt;=1.8 m      | &lt;=1.5 m    | &lt;=1.3 m        |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: No Textured-surface \[2.4.7\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Bus Station Violations \[2.4\] (Refer to RSD)

Sub Section: Pedestrian Walk Width \[2.4.8\] (Refer to RSD)

| Dynamical Input Name  | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|-----------------------|-------|--------------|-----------------|---------------|-------------------|
| Pedestrian Walk Width | Float |              | &lt;=1.3 m      | &lt;=1.2 m    | &lt;=1.0 m        |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: Signboard \[2.5.1\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Signboard            | Float |              | &lt;=2.2 m      | &lt;=2.1 m    | &lt;=2.0 m        |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: RCRD Height \[2.5.2\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| RCRD Height          | Float | &gt;=1.1 m   | &gt;=1.3 m      | &gt;=1.5 m    | &gt;=1.6 m        |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: Obstacle \[2.5.3\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: Garbage Can Height \[2.5.4\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Garbage Can Height   | Float |              | &lt;=1.2 m      | &lt;=1.1 m    | &lt;=1.0 m        |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: Garbage Can Height \[2.5.5\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Bench Height         | Float |              | &lt;=0.9 m      | &lt;=0.8 m    | &lt;=0.7 m        |

Main Section: Street Decoration Violations \[2.5\] (Refer to RSD)

Sub Section: BP Slot Height \[2.5.6\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Bench Height         | Float |              | &lt;=0.9 m      | &lt;=0.8 m    | &lt;=0.7 m        |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Entrance Distinction \[2.6.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Ramp Slope \[2.6.2\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity     | Medium Severity | High Severity  | Critical Severity |
|----------------------|-------|------------------|-----------------|----------------|-------------------|
| Ramp Slope           | Float | &gt;=0,083(1/12) | &gt;=0,09(1/11) | &gt;=0,1(1/10) | &gt;=0,11(1/9)    |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Ramp Width \[2.6.3\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Ramp Width           | Float |              | &lt;=890mm      | &lt;=850mm    | &lt;=830mm        |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Ramp Surface \[2.6.4\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Stairway \[2.6.5\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: No Safety Rail \[2.6.6\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Safety Rail Height \[2.6.7\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Safety Rail Height   | Float | &gt;1000 mm  | &gt;=1200mm     | &gt;=1400mm   | &gt;=1500mm       |

Main Section: Building Reachability Violations \[2.6\] (Refer to RSD)

Sub Section: Safety Rail Width \[2.6.8\] (Refer to RSD)

| Dynamical Input Name | Type  | Low Severity | Medium Severity | High Severity | Critical Severity |
|----------------------|-------|--------------|-----------------|---------------|-------------------|
| Safety Rail Width    | Float |              | &lt;=1.4m       | &lt;=1.2m     | &lt;=1.0m         |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Stoop \[2.7.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Door \[2.7.2\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Reception Area \[2.7.3\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Corridor \[2.7.4\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Elevator Area and Element \[2.7.5\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Stairway \[2.7.6\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: WC \[2.7.7\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: WC \[2.7.8\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Ramp \[2.7.9\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Building Element Violations \[2.7\] (Refer to RSD)

Sub Section: Elevator Voiced Warning \[2.7.10\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Lightning Violations \[2.8\] (Refer to RSD)

Sub Section: Bright \[2.8.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Lightning Violations \[2.8\] (Refer to RSD)

Sub Section: Heterogeneous \[2.8.2\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Colour Violations \[2.9\] (Refer to RSD)

Sub Section: Non Standard Colour \[2.9.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Switch and Plug Violations \[2.10\] (Refer to RSD)

Sub Section: Non Standard Switch or Plug \[2.10.1\] (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

Main Section: Other Violations \[2.10\] (Refer to RSD)

Sub Section: None (Refer to RSD)

| Dynamical Input Name | Type | Low Severity                   | Medium Severity                | High Severity                  | Critical Severity              |
|----------------------|------|--------------------------------|--------------------------------|--------------------------------|--------------------------------|
|                      |      | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users | Will only be assessed by users |

## System Object Model

![System Object Model](https://github.com/erhan355/Swe573/blob/master/Images/ClassDiagram.png).

## System Data Model

![System Object Model](https://github.com/erhan355/Swe573/blob/master/Images/DatabaseDiagram.jpg).