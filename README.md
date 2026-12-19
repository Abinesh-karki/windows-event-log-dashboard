# Windows Event Log Monitoring Dashboard

A real-time dashboard that streams Windows **System**, **Application** and **Security** event logs to a web page.

Built with Python, Flask, Flask-SocketIO and pywin32.

## What it does

- Reads the Windows event logs with `win32evtlog` and parses each record's event ID, source, type (Error, Warning, Information, Audit Success, Audit Failure), time and message.
- Pushes results to the browser over Socket.IO, so the table updates without a page reload.
- Filters by event ID, source and keyword.
- Structured error handling and debug logging, so a failed log read is reported instead of crashing.

## Run it

Windows only (pywin32 reads the native event log). Reading the Security log needs an Administrator terminal.

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000.

## Layout

```
app.py              Flask + Socket.IO server and event log reader
templates/index.html
static/app.js       Socket.IO client, filters and table rendering
static/styles.css
```

Built by [Abinesh Karki](https://abineshkarki.com.np/) as a SIEM summer class project.
