# 🖥️ WebTours_Server — HP WebTours Local Server

This repository contains the HP WebTours sample application server,
required to run any WebTours LoadRunner VuGen scripts.

## ⚙️ Starting the Server

1. Clone or download this repository to your Windows machine
2. Double-click `StartServer.bat`
3. Keep the window open while running VuGen scripts
4. Verify the server is running: http://localhost:1080/WebTours/

## 🔗 Related Scripts

- [WebTours_BookTicket](https://github.com/theva1211/WebTours_BookTicket)

## ⚠️ Notes

- Windows only (Apache bundled as .exe)
- Runs on port 1080 (configured in conf/httpd.conf)
- Do not close the StartServer.bat window during a test run