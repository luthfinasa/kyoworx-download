# Kyoworx Systems downloads

**English** | [Bahasa Indonesia](README.id.md)

Windows applications for people who work with machine and business data. They run on your own computer, need no coding, and send nothing to us.

> **These are beta versions.** They are ready to try, but not yet proven in daily production. Try them on test data or a non-critical system first, and keep backups of your data.

| Application | What it does | Download |
|---|---|---|
| **OMNIBUS** 1.0.1 beta | Reads PLCs, meters and sensors, and logs the values automatically | [**OMNIBUS-Setup-1.0.1.exe**](https://github.com/luthfinasa/kyoworx-download/releases/download/omnibus-v1.0.1/OMNIBUS-Setup-1.0.1.exe) (73 MB) |
| **EXTRACT!** 1.0.0 beta | Takes the data you need from a database or web API and saves it as a clean file | [**EXTRACT-Setup-1.0.0.exe**](https://github.com/luthfinasa/kyoworx-download/releases/download/extract-v1.0.0/EXTRACT-Setup-1.0.0.exe) (87 MB) |

Both need Windows 10 or 11, 64-bit. The Free edition works right after installation: no account, no license and no time limit.

## OMNIBUS

![OMNIBUS showing live values and a trend chart](images/omnibus.png)

Connect a device, choose the values you want, and watch them arrive as live numbers and charts while OMNIBUS saves them for you. No device at hand? Open **Help > Open demo project** and press **Start all**.

| | Free edition |
|---|---|
| Devices | 1 |
| Tags (values you log) | up to 50 |
| Connections | Modbus TCP, Modbus RTU, MQTT, built-in demo device |
| Save to | CSV files, SQLite |
| Running | while the OMNIBUS window is open |

A Pro or Enterprise license removes the device and tag limits, and adds more protocols, more databases and logging in the background.

## EXTRACT!

![EXTRACT! with a table connected and its columns listed](images/extract.png)

*The picture shows the Pro edition.*

Connect to your data, tick the columns you need, set a date range and save the result.

| | Free edition |
|---|---|
| Rows | up to 1,000 per export |
| Sources | MySQL / MariaDB, REST API |
| API sign-in | none, API key, bearer token, basic |
| Save to | CSV, JSON |

A Pro or Enterprise license removes the row limit, and adds more sources, Excel files and export to a database. Scheduled exports are part of Enterprise.

## Installing

1. Download the installer from the table above and open it.
2. Windows may show a blue **"Windows protected your PC"** window. It appears because the installer is new and does not carry a paid signing certificate yet. Click **More info**, then **Run anyway**.
3. Follow the steps. OMNIBUS asks for administrator permission. EXTRACT! can be installed for you only, without it.
4. Press **F1** inside the application to open the full user manual. It works offline.

To make sure your download is the original file, open PowerShell in the download folder, run the line below, and compare the result with the SHA-256 on the [release page](https://github.com/luthfinasa/kyoworx-download/releases):

```powershell
Get-FileHash .\OMNIBUS-Setup-1.0.1.exe
```

To remove an application, use **Settings > Apps** in Windows.

## Found a problem?

Write to **contact@kyoworx.my.id** in English or Indonesian. Tell us the application and version (**Help > About**), your Windows version, what you did and what happened. A screenshot helps. Please leave out passwords and confidential data.

## Licenses

- To ask about a Pro or Enterprise license, visit [kyoworx.my.id](https://kyoworx.my.id/en/) or write to the address above.
- The applications are proprietary software of Kyoworx Systems. The license agreement is shown during installation; its wording may still change before the final release.
- They include open-source libraries. Their licenses, their source code and how to replace them are on each [release page](https://github.com/luthfinasa/kyoworx-download/releases).

© 2026 Kyoworx Systems
