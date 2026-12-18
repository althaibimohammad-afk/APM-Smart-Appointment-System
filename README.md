<div align="center">

# APM — Smart Appointment Management System

### An Automated Appointment Booking & Management Platform

A complete appointment management demo built with n8n, SQLite, HTML, CSS, and JavaScript.

<img src="screenshots/APM%20Smart%20Appointment%20Showcase.png" alt="APM Smart Appointment Management System" width="100%">

**Portfolio Project · Workflow Automation · Full-Stack Application**

</div>

---

## Overview

APM (Appointment Management System) is a portfolio project that demonstrates how workflow automation can power a complete appointment booking and management platform.

The system provides two separate web interfaces:

- **Customer Portal:** Customers can explore services, check availability, book appointments, and manage their bookings.
- **Admin Dashboard:** Administrators can manage appointments, customers, services, reports, and system activity.

The backend is powered by **n8n**, while **SQLite** handles persistent data storage.

## System Architecture

The application follows a simple automation-driven architecture:

```text
       CUSTOMER PORTAL          ADMIN DASHBOARD
              │                       │
              │                       │
              ▼                       ▼
       Customer Webhook          Admin API
              │                       │
              └──────────┬────────────┘
                         │
                         ▼
                    n8n Workflows
                         │
              ┌──────────┼──────────┐
              │          │          │
              ▼          ▼          ▼
           Booking    Validation   Error
           Logic      & Processing Handling
              │          │          │
              └──────────┼──────────┘
                         │
                         ▼
                    SQLite Database
```

## Customer Portal

A dedicated interface designed to make appointment booking straightforward.

### Main Features
- Browse available services.
- View service prices and durations.
- Check appointment availability.
- Book appointments.
- Retrieve existing appointments.
- Cancel bookings.

### Screenshots

**Customer Home**

<img src="screenshots/01-customer-home.png" width="100%" alt="Customer Portal Home">

**Available Services**

<img src="screenshots/02-customer-services.png" width="100%" alt="Customer Services">

**Appointment Booking**

<img src="screenshots/03-customer-booking.png" width="100%" alt="Appointment Booking">

## Admin Dashboard

A separate administrative workspace for managing appointment operations.

### Main Features
- Overview dashboard with appointment statistics.
- Appointment search and management.
- Customer records.
- Service management.
- Reports and operational activity.
- Protected administrative API access.

### Screenshots

**Dashboard Overview**

<img src="screenshots/04-admin-dashboard.png" width="100%" alt="Admin Dashboard">

**Appointment Management**

<img src="screenshots/05-admin-appointments.png" width="100%" alt="Admin Appointments">

**Service Management**

<img src="screenshots/06-admin-services.png" width="100%" alt="Admin Services">

## n8n Workflow Automation

n8n acts as the backend automation and API layer, connecting the frontend interfaces to the database.

The project includes four workflows:

| Workflow | Description |
|---|---|
| APM - Smart Appointment Management System | Main customer operations, booking, availability, updates, cancellations, and appointment lookup. |
| APM - Admin API | Handles administrative operations through a protected API endpoint. |
| APM - Error Handler | Centralized workflow error handling and activity logging. |
| APM - Database Initialization | Creates and initializes the database structure. |

### Main Workflow

<img src="screenshots/07-n8n-workflow.png" width="100%" alt="APM Main n8n Workflow">

### Automation Capabilities

- Webhook-based request handling.
- Appointment creation and management.
- Availability validation.
- Database operations.
- Error handling and activity logging.
- Scheduled appointment reminder logic.

## Database Design

The application uses SQLite for structured data storage.

The database includes five main tables:

| Table | Purpose |
|---|---|
| `customers` | Customer information |
| `services` | Available services, prices, and durations |
| `appointments` | Appointment records and booking details |
| `activity_logs` | System activity and error records |
| `appointment_reminders` | Appointment reminder tracking |

### Database Features
- Relational data structure.
- Foreign key relationships.
- Appointment overlap prevention using database triggers.
- Persistent storage through SQLite.

## Service Catalogue

The demonstration database includes four example services:

| Service | Duration | Price |
|---|---:|---:|
| Consultation | 30 minutes | 15 JOD |
| Technical Support | 45 minutes | 20 JOD |
| Maintenance | 60 minutes | 30 JOD |
| Training Session | 90 minutes | 40 JOD |

## Technology Stack

| Technology | Usage |
|---|---|
| n8n | Workflow automation and backend logic |
| SQLite | Database management |
| HTML5 | Frontend structure |
| CSS3 | Interface styling |
| JavaScript | Frontend functionality and API communication |
| Docker Desktop | Local n8n environment |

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
└── README.md
```

## Local Setup

This project was developed and demonstrated locally using n8n and SQLite.

### Requirements

- Docker Desktop
- n8n (Version 2.44.6)
- SQLite support in the n8n environment
- A modern web browser

### Setup Steps

1. Start your local n8n instance.
2. Import the four workflow JSON files from the `workflows` directory.
3. Configure the required n8n credentials.
4. Make the SQLite database available to the n8n container at:

```text
/data/appointment_system.db
```

5. Configure the frontend webhook endpoints to match your local n8n instance.
6. Open the customer portal or admin dashboard HTML file in your browser.

**Default local n8n address:**

```text
http://localhost:5678
```

Some environment-specific configuration may be required when importing the workflows into another n8n instance.

## Security Considerations

- Customer and administrator interfaces are separated.
- Administrative API access uses Basic Authentication.
- Credentials should be stored in n8n, not inside frontend files.
- API keys, passwords, and private credentials must never be committed to the repository.
- Public deployment requires HTTPS, appropriate CORS configuration, and production-ready credential management.

## Project Scope

APM is a portfolio and demonstration project designed to showcase practical skills in workflow automation, application integration, database management, and web development.

It is a locally demonstrated system, not a production-hosted commercial service.

## Key Skills Demonstrated

- Workflow Automation with n8n.
- Webhook and API Integration.
- SQLite Database Design.
- Frontend Development.
- JavaScript and Data Processing.
- Appointment Scheduling Logic.
- Error Handling.
- Authentication and Access Control.
- System Integration and Architecture.

---

<div align="center">

### APM — Smart Appointment Management System

**Built with n8n · SQLite · HTML · JavaScript**

*Automation-driven application development.*

</div>
