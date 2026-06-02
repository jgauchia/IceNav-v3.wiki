# Web File Server

IceNav includes a small **web file server** to manage the files on the SD card over WiFi from any browser — convenient for uploading GPX tracks or inspecting map folders without removing the card.

<p align="center"><img src="images/webfile.png" width="400"></p>

## Requirements

- An active **WiFi** connection (configure it via the [CLI](Tech-CLI) with `nmcli`).
- The server starts automatically if automatic network connection is enabled, or can be toggled with the `webfile` CLI command.

## Access

With the device connected to your network, open a browser and go to:

```
http://icenav.local
```

(`icenav.local` is published via mDNS; if your system doesn't resolve `.local` names, use the device IP shown in the CLI `info`.)

## What you can do

- Browse the SD card folder structure (`MAP`, `NAVMAP`, `ROUTE`, GPX tracks…).
- Upload and delete files.
- Manage tracks and other user data remotely.

> The web server and WiFi are features of the ESP32-S3 radio. On future radio-less platforms these would require an external co-processor or be unavailable — see the project roadmap.
