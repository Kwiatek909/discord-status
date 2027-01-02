# Discord Rich Presence - Kwiatek

A simple Windows program that lets you set and update your custom **Discord Rich Presence** status on your profile in real time.

The application is portable: just run `.exe`. Python and additional libraries are not required, only the Discord desktop app.

## Main Features

- **Custom Discord status** – set the main activity (`details`) and an additional description (`state`).
- **Discord-style preview** – see an approximate preview of your status before you send it.
- **Image support** – add a large and small image using a direct `https://...` link or an asset name from the Discord Developer Portal, along with custom hover text.
- **Activity timer** – choose one of three modes:
  - **None** – no custom timer,
  - **Elapsed time** – counts up from the moment you click *START* (with an optional offset in minutes),
  - **Countdown** – counts down for a specified number of minutes.
- **Activity clock** – shows the elapsed or remaining time inside the app.
- **System tray controls** – open the window, start/update or stop the status, or quit the program.
- **Automatic configuration saving** – the Application ID, texts, links, timer options and theme are saved as you change them.
- **Dark and light theme** – toggle in the top-right corner of the window.

## How to Run and Use

1. Put `.exe` in its own folder, in a location where it can create files (for example, not `Program Files`).
2. Make sure the **Discord** desktop app is running.
3. Run `.exe`.
4. In the [Discord Developer Portal](https://discord.com/developers/applications), create a new application (its name is displayed as the activity title) and copy the **Application ID**.
5. Paste the ID into the **Application** field. It is saved automatically.
6. Enter your status text, optionally add images, and choose a timer mode.
7. Click **START / UPDATE** to turn on or refresh the status.
8. To turn the status off, click **STOP** or choose **Quit** from the tray menu.

## Files and Folders

```
project/
├── .exe
└── settings/
    └── settings.json
```

The `settings` folder is created automatically next to the program. The graphics are built into the `.exe`, so you don't need a separate `graphics` folder.

If you have an older `settings.json` next to the program and there is no `settings/settings.json` yet, it is moved there automatically.

## Notes

- Antivirus software may flag programs built with PyInstaller. Don't disable your antivirus; add an exception only for a file you built yourself or got from a source you trust.
- Decimal values for minutes use a dot (e.g. `1.4`).
- The status is sent through the Discord client running on your computer. The preview also connects to the internet to get the application name and images.
- Closing the window minimizes the program to the system tray. Use **Quit** in the tray menu to exit completely.
