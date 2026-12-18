<div align="center">

# APM — Smart Appointment Management System

**A portfolio demo of an end-to-end appointment booking and management system**

Customers book and manage appointments through a dedicated portal, while administrators manage bookings, customers, services, and reports through a separate dashboard. n8n orchestrates the backend workflows, with SQLite providing persistent storage.

![APM Showcase](screenshots/APM%20Smart%20Appointment%20Showcase.png)

![Project Status](https://img.shields.io/badge/Project-Portfolio%20Demo-2563eb?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-n8n-ff6d5a?style=for-the-badge&logo=n8n&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite-003b57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## Overview

APM (Appointment Management System) is a demonstration project that brings appointment booking, administration, and workflow automation together in one application.

The system is split into two distinct interfaces:

- **Customer Portal:** lets customers browse available services, view prices and durations, book appointments, and look up or cancel their own bookings.
- **Admin Dashboard:** gives administrators a separate workspace to review appointments, manage customers and services, and view operational reports and activity.

The application uses **n8n** as its workflow automation and API layer, and **SQLite** as its database.

> **Project scope:** This repository showcases a portfolio/demo implementation. It is not presented as a production-ready, publicly hosted service.

## Project Preview

### Customer Portal

Customers can explore the available services and move through a straightforward booking process.

<p align="center">
  <img src="screenshots/01-customer-home.png" alt="APM customer portal home page" width="88%">
</p>

<p align="center">
  <img src="screenshots/02-customer-services.png" alt="APM customer services and pricing" width="88%">
</p>

<p align="center">
  <img src="screenshots/03-customer-booking.png" alt="APM customer appointment booking form" width="88%">
</p>

### Admin Dashboard

The administration interface provides a separate view for managing appointment operations.

<p align="center">
  <img src="screenshots/04-admin-dashboard.png" alt="APM admin dashboard overview" width="88%">
</p>

<p align="center">
  <img src="screenshots/05-admin-appointments.png" alt="APM appointment management" width="88%">
</p>

<p align="center">
  <img src="screenshots/06-admin-services.png" alt="APM service management" width="88%">
</p>

## Automation Architecture

n8n coordinates the application logic between incoming requests and the SQLite database. The exported workflows are included in the [`workflows/`](workflows/) directory.

<p align="center">
  <img src="screenshots/07-n8n-workflow.png" alt="APM n8n automation workflow" width="100%">
</p>

### Included workflows

| Workflow | Responsibility |
|---|---|
| `APM - Smart Appointment Management System` | Main customer-facing operations, including customer creation, availability checks, appointment creation, updates, cancellation, lookup, and reports routing where applicable. |
| `APM - Admin API` | Handles administrative API operations through a protected endpoint. |
| `APM - Error Handler` | Centralizes workflow error handling and records execution failures in the activity log. |
| `APM - Database Initialization` | Initializes the database schema and supporting database objects. |

### High-level request flow

1. A customer or administrator submits a request through the relevant portal.
2. The request is sent to the corresponding n8n webhook.
3. The workflow validates and processes the requested operation.
4. n8n reads from or writes to the SQLite database.
5. The workflow returns a response to the requesting interface.
6. Relevant operational events and errors can be recorded for review.

## Core Features

### Customer features
- Browse services with their prices and durations.
- Submit an appointment booking.
- Check appointment availability.
- Retrieve an appointment using its reference and the required ownership details.
- Request cancellation of an existing appointment.

### Administrative features
- View an overview of appointment activity.
- Search and review appointments.
- Update or cancel appointments.
- View customer records.
- Review and manage service records.
- Access reports and activity information.

### Automation and data handling
- Separate customer-facing and administrative API paths.
- n8n-driven request processing.
- SQLite persistence.
- Database-level protection against overlapping appointments.
- Centralized workflow error handling.
- Scheduled appointment reminder workflow logic.

## Example Service Catalogue

The demo database includes the following service examples:

| Service | Duration | Price |
|---|---:|---:|
| Consultation | 30 minutes | 15 JOD |
| Technical Support | 45 minutes | 20 JOD |
| Maintenance | 60 minutes | 30 JOD |
| Training Session | 90 minutes | 40 JOD |

These are demonstration values and can be changed in the system.

## Technology Stack

| Technology | Role |
|---|---|
| **n8n** | Workflow automation, webhook endpoints, and application logic |
| **SQLite** | Relational data storage |
| **HTML** | Customer and administrator interfaces |
| **CSS** | Layout and visual styling |
| **JavaScript** | Frontend interactions and API requests |
| **Docker Desktop** | Local n8n runtime environment |

## Repository Structure

```text
APM-Smart-Appointment-System/
│
├── frontend/
│   ├── customer-portal.html
│   └── admin-dashboard.html
│
├── workflows/
│   ├── APM - Smart Appointment Management System.json
│   ├── APM - Admin API.json
│   ├── APM - Error Handler.json
│   └── APM - Database Initialization.json
│
├── database/
│   └── appointment_system.db
│
├── screenshots/
│   ├── APM Smart Appointment Showcase.png
│   ├── 01-customer-home.png
│   ├── 02-customer-services.png
│   ├── 03-customer-booking.png
│   ├── 04-admin-dashboard.png
│   ├── 05-admin-appointments.png
│   ├── 06-admin-services.png
│   └── 07-n8n-workflow.png
│
├── documentation/
│   └── APM-audit-report-ar.md
│
├── .gitignore
└── README.md
```

## Local Demo Setup

This repository contains the frontend files, workflow exports, and a demo database. The n8n instance and its credentials are configured separately in the local environment.

### 1. Requirements
- Docker Desktop
- n8n (the project was built with n8n `2.44.6`)
- SQLite support in the n8n environment

### 2. Start n8n

Start your local n8n instance using your own Docker configuration. The default local editor address is:

```text
http://localhost:5678
```

### 3. Import the workflows

In n8n:

1. Open the **Workflows** area.
2. Import the JSON files from the `workflows/` directory.
3. Review the nodes and workflow connections.
4. Configure the required credentials and environment-specific settings in n8n.
5. Set the workflows to the appropriate active state for your local demo.

### 4. Configure the database

Make the SQLite database available to the n8n container at the path expected by the database nodes:

```text
/data/appointment_system.db
```

Ensure the host database directory is mounted into the container and that n8n has permission to read and write the database.

### 5. Open the interfaces

Open the HTML files from the `frontend/` directory in a browser.

The frontend must point to the webhook URLs configured in your own n8n instance. Update the endpoint settings if your local or hosted URL differs from the original demo configuration.

> **Important:** Local setup values, webhook URLs, authentication settings, and credentials may need adjustment when importing the workflows into another environment.

## Security Notes

- The customer portal and admin dashboard are separate interfaces.
- Administrative API access is protected separately from customer-facing operations.
- Keep passwords, API keys, OAuth tokens, and other credentials inside n8n credentials or environment variables.
- Do not commit secrets, private credentials, or real customer information to GitHub.
- Review CORS, HTTPS, authentication, and endpoint configuration before exposing any instance to the public internet.

## Current Project Scope

The project has been built and reviewed as a local portfolio demonstration. The interfaces, workflow exports, and database are provided to demonstrate the system design and automation approach.

A public production deployment is outside the scope of this repository. Reminder delivery also depends on valid credentials and configuration in the environment where the workflows are run.

## What This Project Demonstrates

- Designing a multi-interface application with separate customer and administrator experiences.
- Building API-style workflows with n8n webhooks.
- Connecting workflow automation to a relational SQLite database.
- Managing appointment availability and booking operations.
- Applying database constraints to protect appointment scheduling.
- Handling workflow errors and recording operational activity.
- Connecting a lightweight web frontend to an automation backend.

---

<div align="center">

**APM — Smart Appointment Management System**  
*Workflow Automation · Web Interfaces · SQLite · n8n*

</div>
