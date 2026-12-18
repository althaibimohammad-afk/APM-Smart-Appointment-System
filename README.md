![APM — Smart Appointment Management System](https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/APM-Smart-Appointment-Showcase.png)

<div align="center">

# APM — Smart Appointment Management System

**An appointment booking and management system combining customer self-service, administrative operations, n8n workflow automation, and SQLite persistence.**

</div>

---

## Overview

APM provides a customer booking experience and a separate administrative workspace. n8n routes requests and applies booking rules, while SQLite stores customers, services, appointments, reminder records, and activity logs.

## Key Features

- Separate customer and administrator access paths.
- Service catalogue with prices and durations.
- Availability checks and appointment booking with overlap prevention.
- Customer appointment lookup and cancellation using the booking reference and owner email.
- Protected administrative operations for appointments, customers, services, reports, and activity.
- Scheduled appointment reminders with duplicate prevention.
- Centralized workflow error handling and activity logging.

## Customer Portal

Customers can review services, check available appointment times, create bookings, look up their own appointments, and request cancellations.

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/01-customer-home.png" alt="Customer Portal home page" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/03-customer-booking.png" alt="Customer appointment booking form" width="100%">
</p>

## Admin Dashboard

The separate admin interface supports appointment search and updates, customer and service management, reports, and activity review. Administrative API requests are protected with Basic Authentication.

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/04-admin-dashboard.png" alt="Admin Dashboard overview" width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/05-admin-appointments.png" alt="Admin appointment management" width="100%">
</p>

## Workflow Automation

n8n provides the webhook and workflow layer for customer bookings and protected administrative operations. Workflows handle request routing, input validation, appointment availability, database operations, error handling, activity logging, and scheduled reminders.

<p align="center">
  <img src="https://raw.githubusercontent.com/althaibimohammad-afk/APM-Smart-Appointment-System/main/screenshoots/07-n8n-workflow.png" alt="APM n8n workflow automation" width="100%">
</p>

## Database

SQLite provides persistent relational storage for:

| Table | Purpose |
|---|---|
| customers | Customer contact details. |
| services | Service names, prices, durations, and availability. |
| appointments | Booking details, timing, and status. |
| activity_logs | System activity and workflow errors. |
| appointment_reminders | Reminder records and send status. |

The schema uses customer and service relationships and a uniqueness rule to prevent duplicate reminder records. Appointment time conflicts are checked before a booking is accepted.

## Technology Stack

| Technology | Role |
|---|---|
| n8n | Webhooks, workflow routing, automation, and error handling |
| SQLite | Relational data storage |
| HTML | Customer and administrative interface structure |
| CSS | Responsive interface styling |
| JavaScript | Interface behavior and API requests |
| Docker | Local n8n runtime |

## System Architecture

<pre>
Customer Portal ──> Public Webhook ──┐
                                    ├──> n8n Workflows ──> SQLite
Admin Dashboard ──> Basic Auth API ─┘
                                            ├── Customers and services
                                            ├── Appointments and reminders
                                            └── Activity and error logs
</pre>

Customer and admin requests use separate webhook paths. The admin API requires Basic Authentication; the customer path exposes only booking-related actions.

## Local Setup

### Requirements

- Docker with an n8n instance.
- SQLite support in the n8n runtime.
- A modern web browser.

### Steps

1. Start n8n locally. The default address used by the interfaces is http://localhost:5678.
2. Import the workflow definitions from the workflows/ directory.
3. Make the SQLite database available and writable at /data/appointment_system.db inside the n8n runtime.
4. Configure required credentials in n8n, including the admin Basic Auth credential and the email credential if reminders are enabled.
5. Set the frontend webhook URLs to match the n8n instance and configure CORS for the site origin.
6. Open the customer or admin HTML page from frontend/.

For an internet-facing deployment, configure HTTPS, a production webhook hostname, a specific CORS origin, and credentials in the deployment environment.

## Technical Skills Demonstrated

- Workflow orchestration and webhook-based API design.
- SQLite data modeling, SQL operations, and persistent storage.
- Appointment scheduling, duration handling, availability checks, and conflict validation.
- Frontend development and API integration with HTML, CSS, and JavaScript.
- Basic Authentication and separation of customer and admin operations.
- Error handling, activity logging, and duplicate reminder prevention.
- Local service deployment with Docker.
