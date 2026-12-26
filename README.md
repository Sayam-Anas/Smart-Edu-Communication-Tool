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

## How It Works

### Step 1 — Login

![Step 1 Login](annotated-login-page.png)

- The application opens directly on the College App Login screen.
- Enter the staff username first. Pressing Enter in the username box moves directly to the password box.
- The password stays hidden while typing.
- A wrong password shows Access Denied and clears the password box.
- The correct password opens the WhatsApp Connectivity Setup page.

### Step 2 — WhatsApp Setup

![Step 2 WhatsApp Setup](annotated-whatsapp-setup.png)

- Click Open WhatsApp Web to open WhatsApp Web in Chrome.
- Scan the QR code to log in to WhatsApp Web. Student contacts do not need to be saved.
- The status text changes from Opening WhatsApp Web to Please ensure that you have logged in to WhatsApp.
- Proceed activates by itself in about 10–15 seconds after login.
- Click Proceed to open the main page. Back to Login returns to the login page.

### Step 3 — Message and Numbers

![Step 3 Message and Numbers](annotated-main-message-numbers.png)

- Write the message in the Message box. The + Image button attaches an image such as a poster, timetable or notice. Only an image can be selected there.
- Numbers can be added in three ways, one method at a time: Enter Numbers for manual entry, Upload Numbers for an Excel/CSV file, and Extract From Image for OCR extraction from an image.
- Only 10-digit and +91 formats are accepted. Numbers are cleaned and shown in the Numbers List in +91 format.
- Invalid numbers are rejected with the reason shown in the Log, and duplicate numbers are removed automatically.
- Send Message becomes enabled only when there are numbers plus a message, an image, or both.

### Step 4 — Send, Log and Status

![Step 4 Send Log and Status](annotated-main-send-status.png)

- Clicking Send Message first shows a Confirm Send dialog.
- Messages are sent one by one with a 12-second gap between messages.
- The Log box shows every step: numbers loaded, numbers rejected with reason, and sending progress such as Attempting to send message 1/5.
- The Status box shows each number with time and 12 sec. A tick means the message succeeded and a cross means it failed.
- The Help button opens tips and Timer Settings to change the gap between messages. Logout returns to the login page.

### Step 5 — Continue and Download

![Step 5 Continue and Download](annotated-continue-download.png)

- Stop pauses sending, for example Sending PAUSED at contact #4.
- Continue resumes sending from the same number, for example Continue (1 left).
- When all messages are sent, the button becomes Done and the Log shows the summary of successful and failed messages.
- The Download button appears in the Status box and downloads the Excel status report (status.xlsx).
- The report shows which numbers received the message and which did not, so failed numbers can be messaged again later.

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
