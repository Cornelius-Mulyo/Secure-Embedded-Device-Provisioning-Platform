# Secure Embedded Device Provisioning Platform (Case Study)

## Overview

This repository documents a case study based on work completed during my Software & Embedded Systems Engineering internship. The project focused on designing a secure provisioning platform for software-defined radio (SDR) devices by implementing role-based access controls (RBAC) that allowed customers to safely configure approved device settings while protecting critical system functionality.

> **Disclaimer:** The original implementation contains proprietary source code and cannot be shared publicly. This repository documents the engineering problem, solution, and technical decisions without exposing confidential information.

---

## Problem

The desktop provisioning application allowed engineers to configure every aspect of an embedded radio device. While this flexibility was useful for development and manufacturing, exposing all configuration options to customers increased the risk of accidental device misconfiguration.

The goal was to create a secure customer-facing experience that limited access to approved configuration settings while preventing unauthorized modifications to critical system parameters.

---

## My Contributions

- Implemented role-based access control (RBAC) for customer and administrator accounts.
- Restricted access to high-risk configuration controls, including YAML and JSON editing.
- Allowed customers to safely modify approved configuration settings while protecting critical device functionality.
- Improved the overall security and usability of the provisioning workflow for embedded radio devices.

---

## Technologies

- Python
- Java
- Desktop GUI
- Embedded Systems
- Role-Based Access Control (RBAC)
- YAML
- JSON

---

## What I Learned

This project strengthened my understanding of secure software design, user permission management, embedded device provisioning, and the importance of applying the Principle of Least Privilege when designing customer-facing applications.

Rather than simply adding new functionality, the project emphasized designing software that protects users from making changes that could negatively impact the reliability and security of embedded systems.
