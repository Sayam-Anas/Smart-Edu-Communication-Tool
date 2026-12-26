# Smart Edu-Communication Tool

A Python desktop application for colleges to send bulk and personalised WhatsApp messages to students **without saving their phone numbers** — a cost-effective alternative to the paid WhatsApp Business API for educational communication.

> This repository is a project showcase. The source code is kept private.

## Problem

Teachers and college staff spend a lot of time sending the same announcements, schedules and reminders to students one by one on WhatsApp. Saving hundreds of student numbers is time-consuming, manual messaging causes errors and missed recipients, and the WhatsApp Business API is expensive and complex for small schools and colleges.

## Features

- Secure staff login — wrong password shows Access Denied
- WhatsApp Web QR login — no need to save student contacts
- Send a message with an attached image (poster, timetable, notice)
- Three ways to add numbers — manual entry, Excel/CSV upload, and OCR extraction from an image
- Automatic cleaning — invalid and duplicate numbers are removed and numbers are formatted to +91
- One-click bulk sending with a 12-second gap between messages
- Stop pauses sending and Continue resumes from the same number
- Log shows every step and Status shows tick for success and cross for failure
- Download the Excel status report to retry failed numbers
- Help screen with Timer Settings for the gap between messages
- No paid WhatsApp Business API — built with open-source Python libraries

## Screenshots

### 1. Login
![Login](01-Login.png)

### 2. WhatsApp Setup
![WhatsApp Setup](02-WhatsApp-Setup.png)

### 3. Main Screen
![Main Screen](03-Main-Screen.png)

### 4. Help and Status
![Help and Status](04-Help-And-Status.png)

## Tech Stack

- Python
- Tkinter / CustomTkinter (desktop UI)
- PyWhatKit (WhatsApp messaging)
- Pandas (Excel/CSV number handling)
- pytesseract (OCR number extraction from images)
- Threading (keeps the UI responsive while sending)

## Research Paper and Presentation

- [Research Paper](Smart-Edu-Communication-Tool-Research-Paper.docx) — *A Cost-Effective Alternative to WhatsApp Business API for Educational Communication*
- [Presentation](Smart-Edu-Communication-Tool-Presentation.pptx)

In the paper's test, messages were sent to 50 contacts in about 10 minutes (around 12 seconds per message).

## Team

- Sayam Anas Bidre
- Aishwarya Jamdhade
- Manasi Ratnaparakhe

Guided by Shailesh Patil and Harshada Gore.
Department of Mathematics, Dr. D. Y. Patil Arts, Commerce & Science College, Pimpri, Pune.
