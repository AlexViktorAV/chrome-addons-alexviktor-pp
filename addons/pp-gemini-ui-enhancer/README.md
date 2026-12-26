# Gemini UI Enhancer

**Gemini UI Enhancer** is a lightweight, privacy-first Chrome Extension designed to improve the reading and usability experience on Google Gemini. It provides fine-grained control over the interface, making long conversations and massive code blocks much easier to navigate.

## ✨ Features

All features can be toggled on or off individually via the extension popup:

* **Auto-Collapse Code:** Automatically shrinks long, generated code blocks into a compact view so you don't have to endlessly scroll. Click to expand them when needed.
* **Word Wrap Code:** Forces long lines of code to wrap naturally, completely eliminating horizontal scrolling.
* **Line Counters:** Adds a subtle badge at the top of every code block displaying the total line count.
* **Clean UI Tags:** Hides redundant native interface clutter (like 'Model:' or 'Thinking Level:') for a cleaner reading experience.
* **Response Stamps:** Permanently tags the bottom of each AI reply with the exact model version used (e.g., Flash, Pro), helping you keep track during dynamic conversations.
* **Audio Alerts:** Plays a gentle, unobtrusive chime when Gemini finishes generating a response, so you can safely switch tabs while waiting.

## 🚀 Installation

### Option 1: Chrome Web Store
*(Link coming soon once approved on the Chrome Web Store!)*

### Option 2: Manual Installation (Developer Mode)
If you want to install the extension directly from the source code:

1. Download or clone this repository to your local machine.
2. If downloaded as a `.zip`, extract the folder.
3. Open Google Chrome and navigate to `chrome://extensions/`.
4. Toggle on **Developer mode** in the top right corner.
5. Click the **Load unpacked** button in the top left.
6. Select the folder containing the extension files (the folder containing `manifest.json`).
7. The extension is now installed and ready to use on [Google Gemini](https://gemini.google.com/)!

## ⚙️ Usage

1. Pin the extension to your Chrome toolbar for easy access.
2. Click the extension icon to open the control panel.
3. Toggle the features you want to use.
4. The active Gemini tab will automatically reload to apply your new settings. 

## 🛡️ Privacy Policy

This extension operates **100% locally** on your machine. 

* **No Data Collection:** We do not collect, transmit, distribute, or sell any of your data.
* **No Tracking:** There is no analytics or web history monitoring.
* **Local Storage Only:** Your toggle preferences are saved securely to your local browser storage.

For more details, please read the full [Privacy Policy](index.html).

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).
