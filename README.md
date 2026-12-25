# 🏥 Al-Shifa Clinic: AI Receptionist & Reminder Automation

An n8n automation that works as a clinic's 24/7 front desk. It answers patients in **English and Roman Urdu**, suggests the right specialist, books appointments on Google Calendar without double-booking, records them in Google Sheets, and sends reminders the evening before.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71) ![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4)

## ✨ Features

- **Bilingual chat:** detects the patient's language and replies in it.
- **Symptom-to-specialist matching:** recommends a doctor with their fee and schedule.
- **No double-bookings:** checks the calendar first and offers two nearby slots if one is taken.
- **Schedule rules:** blocks weekends and days a doctor doesn't sit.
- **Privacy check:** requires full name and registered phone number to view, change or cancel a booking.
- **Reschedule and cancel:** keeps Calendar and Sheets in sync.
- **Daily reminders:** at 5:00 PM PKT for the next day's appointments.

## 🔄 How It Works

```mermaid
flowchart LR
    P[Patient message] --> A[AI Agent + Gemini]
    A <--> C[(Google Calendar)]
    A <--> S[(Google Sheets)]
    A --> P
    T[5 PM Schedule Trigger] --> S2[(Tomorrow's appointments)]
    S2 --> G[Gmail reminder]
```

## 👨‍⚕️ Doctors

Clinic hours are Monday to Friday, 12:00 PM to 8:00 PM (last slot 7:30 PM).

| Doctor | Specialty | Days | Fee |
|---|---|---|---|
| Dr. Bilal Ahmed | Dentist & Root Canal | Mon, Wed, Fri | Rs. 1,500 |
| Dr. Ayesha Tariq | Dermatologist | Tue, Thu | Rs. 2,000 |
| Dr. Usman Khalid | Pediatrician | Mon, Tue, Thu | Rs. 1,500 |
| Dr. Hina Salman | Gynecologist | Wed, Fri | Rs. 2,000 |
| Dr. Kamran Raza | Orthopedic & Joint | Mon, Thu, Fri | Rs. 2,000 |

## 🛠️ Tech Stack

- **n8n** (Cloud or self-hosted)
- **Google Gemini** (`gemini-3.5-flash-lite`) with AI Agent and Window Buffer Memory
- **Google Calendar** and **Google Sheets**
- **Gmail** for reminders (can be swapped for WhatsApp Business Cloud API)

## 📁 Files

| File | Purpose |
|---|---|
| `Clinic AI receptionist.json` | Chat, booking, rescheduling and cancellation |
| `appointment reminder.json` | Evening reminders |

## 🚀 Setup

1. **Calendar:** create a secondary Google Calendar named `Clinic appointments`, timezone `Asia/Karachi`.
2. **Sheet:** create a spreadsheet named `Clinic Leads` (tab `Sheet1`) with these headers in row 1:

   `Patient_Name | Phone | Doctor_name | Appointment_Date | Appointment_Time | Service | Status`

   Format the `Phone` column as **Plain Text** to keep leading zeros.
3. **Import:** in n8n, open the menu (...), choose **Import from File**, and import both JSON files.
4. **Timezone:** set each workflow's timezone to `Asia/Karachi`.
5. **Credentials:** connect Gemini, Google Calendar, Google Sheets and Gmail.
6. **Activate** both workflows.
