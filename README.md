# Discord Rich Presence - Kwiatek

A simple Windows program that lets you set and update your custom **Discord Rich Presence** status on your profile in real time.

The application is portable and ready to use—no additional software installation is required. Just download and run the `.exe` file.

## Main Features

- **Custom Discord status** – set the main activity (`details`) and an additional description (`state`).
- **Live Discord preview** – see a preview of how your status will look on Discord.
- **Image support** – add a large and small image (via a direct `https://...` link) along with custom hover text.
- **Activity timer** – choose one of three modes:
  - **None** – displays the status without a timer,
  - **Elapsed time** – counts up from the moment you click *START* (with an option to add an offset in minutes, e.g., to make the status look like it has been running for a while),
  - **Countdown** – counts down for a specified number of minutes.
- **Save default Application ID** – save your ID once to insert it with a single click in the future.
- **Automatic configuration saving** – all entered text, links, and settings are automatically saved in a `settings.json` file next to the program.
- **Dark and light theme** – a convenient appearance toggle in the top-right corner of the window.

## How to Run and Use?

1. Download the program and create a folder for it along with a `/graphics` folder (that's where files will be generated).
2. Make sure the **Discord** desktop app is running on your computer.
3. Run **`Discord Rich Presence - Kwiatek.exe`**.
4. Go to the [Discord Developer Portal](https://discord.com/developers/applications), create a new application (its name will be displayed as the game/activity title on Discord), and copy the **Application ID**.
5. Paste the copied ID into the **Application** field *(you can click "Save default ID" so the program remembers it)*.
6. Enter your status text, optionally add images, and choose a timer mode.
7. Click **START / UPDATE** to turn on or refresh the status.
8. When you want to turn off the status, click **STOP** or close the program.

## Notes

- The program may be flagged by antivirus software, which can sometimes require disabling antivirus protection.
- On the first launch or when settings change, the program automatically creates a `settings.json` file in its folder to store your data.
- You can enter decimal values using a dot for the activity time (e.g., 1.4).
- The program connects strictly locally to the running Discord client on your computer.
- Closing the program normally minimizes it to the taskbar/system tray; make sure to exit it completely to turn it off.