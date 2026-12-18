<div align="center">

# APM — Smart Appointment Management System

### An Automated Appointment Booking & Management Platform

A portfolio project demonstrating an end-to-end appointment booking and management system powered by n8n and SQLite.

<p align="center">
  <img src="https://github.com/althaibimohammad-afk/APM-Smart-Appointment-System/blob/main/screenshots/APM%20Smart%20Appointment%20Showcase.png?raw=true" alt="APM Smart Appointment Management System" width="100%">
</p>

**Portfolio Demo · Workflow Automation · Web Application · Database Integration**

</div>

---

## Overview

APM (Appointment Management System) is a portfolio demonstration of an automation-driven appointment platform.

It provides two separate interfaces:

- **Customer Portal** — customers can browse services, check availability, book appointments, retrieve their bookings, and request cancellations.
- **Admin Dashboard** — administrators can review appointments, manage customer and service records, and access reports and activity information.

The backend operations are orchestrated by **n8n**, while **SQLite** provides persistent relational data storage.

> **Project scope:** This is a locally demonstrated portfolio project, not a production-hosted commercial service.

## System Architecture

The system separates customer and administrative access paths. Requests are received by n8n webhooks, processed by the relevant workflows, and persisted in SQLite.

```text
       CUSTOMER PORTAL              ADMIN DASHBOARD
              |                            |
              v                            v
       Customer Webhook                 Admin API
              |                            |
              +-------------+--------------+
                            |
                            v
                       n8n Workflows
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
         Booking Logic  Validation   Error Handling
              |             |             |
              +-------------+-------------+
                            |
                            v
                     SQLite Database
```

## Customer Portal

A dedicated customer-facing interface for exploring services and managing appointments.

### Capabilities

- Browse available services.
- View service prices and durations.
- Check appointment availability.
- Book an appointment.
- Retrieve an existing appointment.
- Request appointment cancellation.

### Interface Preview

**Customer Home**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/01-customer-home.png" alt="APM Customer Portal Home" width="100%">
</p>

**Services and Pricing**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/02-customer-services.png" alt="APM Customer Services and Pricing" width="100%">
</p>

**Appointment Booking**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/03-customer-booking.png" alt="APM Appointment Booking Form" width="100%">
</p>

## Admin Dashboard

A separate administrative workspace for managing appointment operations.

### Capabilities

- Overview dashboard with appointment statistics.
- Search and review appointments.
- Update or cancel appointments.
- View customer records.
- Manage service records.
- Review reports and activity information.
- Access administrative operations through a protected API.

### Interface Preview

**Dashboard Overview**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/04-admin-dashboard.png" alt="APM Admin Dashboard Overview" width="100%">
</p>

**Appointment Management**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/05-admin-appointments.png" alt="APM Admin Appointment Management" width="100%">
</p>

**Service Management**

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/06-admin-services.png" alt="APM Admin Service Management" width="100%">
</p>

## n8n Workflow Automation

n8n acts as the workflow automation and API layer between the web interfaces and the SQLite database.

The repository includes four exported workflows:

| Workflow | Responsibility |
|---|---|
| `APM - Smart Appointment Management System` | Main customer operations, including customer creation, availability checks, appointment creation, updates, cancellations, and appointment lookup. |
| `APM - Admin API` | Administrative operations through a protected API endpoint. |
| `APM - Error Handler` | Centralized workflow error handling and activity logging. |
| `APM - Database Initialization` | Initializes the database schema and supporting database objects. |

### Main Workflow Preview

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshots/07-n8n-workflow.png" alt="APM n8n Main Workflow" width="100%">
</p>

### Automation Concepts Demonstrated

- Webhook-based request handling.
- API-style workflow routing.
- Appointment availability validation.
- Database read and write operations.
- Centralized error handling.
- Activity logging.
- Scheduled appointment reminder logic.

## Database Design

The project uses SQLite with five main tables:

| Table | Purpose |
|---|---|
| `customers` | Stores customer information. |
| `services` | Stores service names, prices, and durations. |
| `appointments` | Stores appointment and booking records. |
| `activity_logs` | Records relevant system activity and errors. |
| `appointment_reminders` | Tracks appointment reminder records. |

### Database Features

- Relational data structure.
- Foreign key relationships.
- Database triggers to prevent overlapping appointments.
- Persistent local storage through SQLite.

## Demo Service Catalogue

The demonstration database includes four example services:

| Service | Duration | Price |
|---|---:|---:|
| Consultation | 30 minutes | 15 JOD |
| Technical Support | 45 minutes | 20 JOD |
| Maintenance | 60 minutes | 30 JOD |
| Training Session | 90 minutes | 40 JOD |

These are sample values for demonstration purposes.

## Technology Stack

| Technology | Role |
|---|---|
| **n8n** | Workflow automation, webhook endpoints, and backend orchestration |
| **SQLite** | Relational database and persistent storage |
| **HTML5** | Web interface structure |
| **CSS3** | Layout and visual styling |
| **JavaScript** | Frontend interactions and API communication |
| **Docker Desktop** | Local n8n runtime environment |

## Repository Structure

```text
APM-Smart-Appointment-System/
|
+-- frontend/
|   +-- customer-portal.html
|   +-- admin-dashboard.html
|
+-- workflows/
|   +-- APM - Smart Appointment Management System.json
|   +-- APM - Admin API.json
|   +-- APM - Error Handler.json
|   +-- APM - Database Initialization.json
|
+-- database/
|   +-- appointment_system.db
|
+-- screenshots/
|   +-- APM Smart Appointment Showcase.png
|   +-- 01-customer-home.png
|   +-- 02-customer-services.png
|   +-- 03-customer-booking.png
|   +-- 04-admin-dashboard.png
|   +-- 05-admin-appointments.png
|   +-- 06-admin-services.png
|   +-- 07-n8n-workflow.png
|
+-- README.md
```

## Local Setup

The project was developed and demonstrated locally using n8n and SQLite.

### Requirements

- Docker Desktop.
- n8n (project development version: `2.44.6`).
- SQLite support in the n8n environment.
- A modern web browser.

### Setup

1. Start your local n8n instance.
2. Import the four workflow JSON files from the `workflows/` directory.
3. Configure the required credentials in n8n.
4. Make the SQLite database available inside the n8n container at:

   ```text
   /data/appointment_system.db
   ```

5. Ensure the database directory is mounted into the container and is writable by n8n.
6. Configure the frontend webhook endpoints to match your n8n instance.
7. Open the relevant HTML file from `frontend/` in a browser.

**Default local n8n address:**

```text
http://localhost:5678
```

Imported workflows may require environment-specific adjustments, including credentials, webhook URLs, and database paths.

## Security Considerations

- Customer and administrator interfaces use separate access paths.
- Administrative API access is protected with Basic Authentication.
- Credentials should be configured inside n8n, not embedded in frontend files.
- Never commit API keys, passwords, OAuth tokens, or private credentials.
- A public deployment would require HTTPS, an explicit CORS origin policy, secure credential management, and production deployment configuration.

## Project Scope and Limitations

APM is intended to demonstrate practical application development and workflow automation concepts in a local portfolio environment.

- It is not a publicly hosted production service.
- Reminder email delivery depends on valid credentials and configuration in the target n8n environment.
- Local webhook URLs and authentication settings must be adapted when running the project elsewhere.

## Skills Demonstrated

- Workflow automation with n8n.
- Webhook and API integration.
- SQLite database design and data persistence.
- Frontend development with HTML, CSS, and JavaScript.
- Appointment scheduling and availability logic.
- Database constraints and trigger-based validation.
- Workflow error handling and activity logging.
- Authentication and access separation.
- Integration of web interfaces, automation workflows, and a relational database.

---

<div align="center">

### APM — Smart Appointment Management System

**Built with n8n · SQLite · HTML · CSS · JavaScript**

*An automation-driven application development portfolio project.*

</div>
