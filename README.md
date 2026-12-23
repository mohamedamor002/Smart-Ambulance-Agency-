# Smart Ambulance Agency

A desktop application for running an ambulance agency, built with **C++17** and **Qt**, with Arduino modules.

## Features

- **Management**: ambulances, staff, equipment, hospitals, emergencies and bills
- **Staff login** and employee cards generated from an HTML template
- **Bills**: PDF export, statistics and e-mail sending
- **Calendar** with SMS notifications (Twilio)
- **Home screen** with live weather (OpenWeather) and maps (Bing Maps)
- **Assistant** based on the OpenAI API
- **Speech-to-text** (Deepgram)
- **Google Drive** integration through OAuth
- **Arduino**: infrared remote control and a traffic light demo

## Tech stack

C++17, Qt (Widgets, SQL, Charts, Network, WebSockets, SerialPort, Positioning), SQL through ODBC, libcurl, Arduino.

## Getting started

1. Install Qt with the modules listed in `ambulance.pro`, plus libcurl.
2. Create an ODBC data source for your database.
3. Copy the configuration template and fill it in:
   ```bash
   cp config.dist.ini config.ini
   ```
4. Create a `curl-config.pri` file for your machine. It can be empty if libcurl is found by `pkg-config`.
5. Open `ambulance.pro` in Qt Creator, then build and run.

`config.ini` holds your API keys and is ignored by Git. Never commit it.

## Project structure

```
├── ambulance.*, staff.*, equipment.*, hospital.*, bill.*   # business modules
├── event.*, calendar.*                                     # emergencies and calendar
├── assistant.*, audiotranscript.*, weather.*               # external services
├── connection.*, config.*                                  # database and configuration
├── mainwindow.*, logindialog.*, *.ui                       # user interface
└── Arduino/                                                # Arduino sketches
```
