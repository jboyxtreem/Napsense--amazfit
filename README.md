# Nap-Sense

Nap-Sense is a Zepp OS app that detects when you fall asleep, starts your chosen wake-up timer, and alerts you when it's time to wake up.

## Installation

### 1. Download and extract

Download the Nap-Sense ZIP file and extract it somewhere on your computer.

Open the extracted `NapSense` folder. You should see the project files and folders, including `assets`.

### 2. Open a terminal

Open the `NapSense` folder in File Explorer.

You can open a terminal in this folder by either:

- Right-clicking inside the folder and selecting **Open in Terminal**.
- Clicking the File Explorer address bar, typing `cmd`, and pressing Enter.

### 3. Install dependencies and preview

Run these commands one at a time:

```bash
npm install
zeus login
zeus preview
```

If you haven't installed the Zeus CLI yet, run:

```bash
npm install -g @zeppos/zeus-cli
```

`zeus login` will ask you to sign in to your Zepp developer account.

When you run `zeus preview`, select your watch from the available devices. Once compilation finishes, a QR code should appear in the terminal.

### 4. Enable Developer Mode in the Zepp app

On your phone:

1. Open the **Zepp** app.
2. Go to **Profile → Settings → About**.
3. Tap the Zepp app icon seven times until Developer Mode is enabled.
4. Return to your Profile and open your connected watch.
5. Find **Developer Mode** (the exact menu location may vary between app versions).

### 5. Install Nap-Sense on your watch

1. Open **Developer Mode** in the Zepp app.
2. Tap the scan icon in the top-right corner.
3. Scan the QR code displayed in your computer's terminal.
4. Follow the installation prompts.

Nap-Sense should now be installed on your watch!

---

## Troubleshooting

**The `zeus` command is not recognised**

Make sure the Zeus CLI is installed globally:

```bash
npm install -g @zeppos/zeus-cli
```

**The QR code doesn't appear**

Check that you are logged in with `zeus login`, and that you selected the correct watch when prompted.

**Your watch isn't listed**

Make sure your watch is connected to the Zepp app and that you are using the same Zepp account.

---

## Credits

Built for Zepp OS watches using the Zeus CLI.
