# 🚀 Smart Examination Room Allocation System

### Version 1.0

An automated examination room allocation and notification system built using **n8n, Supabase, Google Sheets and Gmail**.

## 📌 About the Project

This project automates the examination room allocation process using workflow automation.

It collects student registration details, assigns examination rooms based on roll numbers, stores student records and sends automated examination notifications through Gmail.

## ✨ Features

- Online student registration.
- Automatic room allocation based on roll numbers.
- Department-based examination schedules.
- Supabase database integration.
- Separate room-wise Google Sheets.
- Automated Gmail notifications.
- Examination timings and reporting instructions.
- Department-specific equipment information.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Supabase | Database Management |
| Google Sheets | Student Record Management |
| Gmail | Automated Notifications |

## ⚙️ Room Allocation Logic

| Roll Number | Assigned Room |
|---|---|
| 0–29 | Room 1 |
| 30–49 | Room 2 |
| 50 and above | Room 3 |

## 🔄 Workflow

1. Student submits the registration form.
2. Student information is stored in Google Sheets.
3. n8n processes the registration details.
4. The system determines the examination room.
5. Student allocation details are stored in Supabase.
6. Student records are organized into room-wise Google Sheets.
7. Gmail sends the examination notification.

## 📚 Learning Outcomes

Through this project, I explored:

- Workflow automation.
- Conditional logic.
- Database integration.
- API integrations.
- Automated email notifications.
- Connecting multiple applications.

## 📌 Project Status

**Version 1.0 – Initial Release**

Future improvements are planned.

## 👨‍💻 Developer

Prasanth Sai
