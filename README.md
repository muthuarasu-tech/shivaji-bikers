# SHIVAJI BIKERS

Bike service and repair management system for a motorcycle workshop, built with Flask, SQLite, and Bootstrap 5.

## Features

- Secure login (password hashing, session-based access)
- Dashboard with total jobs, total billed, spare total, and labor total
- Job entry: customer name, phone, bike name, bike number, bike problem, spare price, labor price
- All jobs list with search by customer name, phone, bike number, or job number
- Printable service bills with shop logo
- Billing page with search and total billed amount
- SQLite database created automatically on first run
- Backup folder support

## Requirements

- Python 3.10+

## Installation

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux / macOS
pip install -r requirements.txt
```

## Run

```bash
python app.py
```

Open http://localhost:5000 in your browser.

Default login:

- Username: `admin`
- Password: `admin123`

Change the password before using the app for real work.

## Database

The SQLite database is created automatically at `instance/sivaji.db` on first run.
It is ignored by Git so your customer data stays private. Use **DB Browser for SQLite** to open it.

## Build a Windows executable (optional)

```bash
python -m PyInstaller --onefile --add-data "templates;templates" --add-data "static;static" app.py
```

The executable is created in `dist/app.exe`.

## Notes

This app runs a local Flask development server. It is meant for use on the shop computer. To reach it from a phone on the same Wi-Fi, run it and open `http://<computer-ip>:5000`, but only on a trusted network.
