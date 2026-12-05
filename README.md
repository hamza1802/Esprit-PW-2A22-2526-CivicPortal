# CivicPortal

![Academic](https://img.shields.io/badge/ESPRIT-2nd%20Year%20Web%20Project%20(2025%E2%80%932026)-111111?style=flat-square)
![Module](https://img.shields.io/badge/Module-ICSI-111111?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JavaScript-111111?style=flat-square)

**Modernizing Public Governance through Digital Accessibility**

Developed as part of the *Introduction to Information Systems Design (ICSI)* module in the 2nd Year Engineering Program at **ESPRIT School of Engineering (2025–2026)**, CivicPortal bridges the gap between citizens and municipal offices by digitizing administrative workflows, eliminating physical bottlenecks, and improving transparency.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Module Branches](#module-branches)
- [Tech Stack](#tech-stack)
- [Contributors](#contributors)
- [Acknowledgments](#acknowledgments)

---

## About the Project

CivicPortal is a centralized hub designed to digitize public municipal services. Citizens can submit document requests, schedule appointments, participate in community forums, and submit feedback through a unified web interface, while municipal workers and administrators validate requests and monitor service metrics.

---

## Key Features

### User Management
- **Role-Based Access**: Tailored frontend views for Citizens, Municipal Workers, and Administrators.
- **Authentication Workflows**: Front-end validation for registration and sign-in (`S'inscrire`, `S'authentifier`).

### Service Requests
- **Digital Document Workflows**: Interfaces for citizens to create, edit, and track administrative requests.
- **Validation Engine**: Worker dashboards for reviewing and approving submitted files.
- **Status Tracking**: Live visual progress indicators for citizen submissions.

### Appointments
- **Smart Scheduling**: Booking and reservation management for municipal services.
- **Digital Receipts**: Confirmation views generated upon successful booking.

### Complaints & Feedback
- **Service Evaluation**: Interactive 1–5 star rating components.
- **Direct Reporting**: Grievance submission forms routed to supervisors.

### Admin Dashboard
- **Performance Analytics**: Visual statistics tracking request throughput and system metrics.
- **System Oversight**: Supervision controls for monitoring overall municipal efficiency.

---

## System Architecture

Designed with **UML** following the ICSI methodology:

- **Functional Analysis**: Use Case Diagrams mapping actor interactions and municipal services.
- **Dynamic Modeling**: Sequence Diagrams defining chronological request/validation flows.
- **Static Modeling**: Analysis Class Diagrams modeling core entities (`Users`, `Requests`, `Appointments`, `Feedback`) and their relationships.

---

## Module Branches

Feature modules are organized across dedicated branches in this repository:

| Branch | Scope |
| --- | --- |
| `integration` | Combined module integration branch |
| `user` / `tryuser` | Citizen, worker & admin user interfaces |
| `requests` | Document request submission & validation |
| `forum` | Community forum discussions |
| `parks&recreation` | Municipal parks & recreation services |
| `transport-ui` | Public transport service UI |
| `template` | Shared layout & UI template |

---

## Tech Stack

Built with standard web technologies (**HTML5**, **CSS3**, **Vanilla JavaScript**) focused on clean DOM manipulation, modular UI views, and responsive layout without heavy framework overhead.

---

## Contributors

- **Hamza** (`@hamza1802`)
- **Ilyes**
- **Hedi**
- **Amine**
- **Amen Allah**

---

## Acknowledgments

- **UP GL-BD** team for their project guidance and tutorials.
- **ICSI Faculty at ESPRIT** for the pedagogical framework and case studies guiding UML modeling and system design.
