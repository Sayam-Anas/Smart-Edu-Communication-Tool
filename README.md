# Smart Edu-Communication Tool

A Python desktop application for colleges to send bulk and personalised WhatsApp messages to students **without saving their phone numbers** — a cost-effective alternative to the paid WhatsApp Business API for educational communication.

> This repository is a project showcase. The source code is kept private.

## Problem

Teachers and college staff spend a lot of time sending the same announcements, schedules and reminders to students one by one on WhatsApp. Saving hundreds of student numbers is time-consuming, manual messaging causes errors and missed recipients, and the WhatsApp Business API is expensive and complex for small schools and colleges.

## Features

- Secure login for authorised college staff
- WhatsApp Web connection through QR login
- Send a message with an optional image to many students in one click
- Add numbers manually, from Excel/CSV files, or extract them from an image using OCR
- Automatic number cleaning: standardises numbers to +91, removes invalid entries and duplicates
- Adjustable delays between messages
- Log and status of successful and failed messages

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
