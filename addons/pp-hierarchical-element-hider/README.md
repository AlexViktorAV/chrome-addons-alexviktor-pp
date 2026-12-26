# Element Hider (Chrome Extension)

Element Hider is a lightweight, privacy-first Chrome extension that allows you to visually select and permanently hide annoying, distracting, or unwanted elements on any webpage. 

Unlike traditional adblockers that rely on massive, maintained filter lists, Element Hider acts as a personalized visual scalpel, allowing you to tailor your own web experience.

## ✨ Features

* **Point-and-Click Builder:** Enter Edit Mode to visually scan the page and select exactly what you want to hide.
* **Smart Rule Generation:** Refine your rules by requiring specific child classes, IDs, links (`href`), or raw text to avoid breaking site layouts.
* **Anti-Popunder Shield:** Editing mode automatically intercepts and neutralizes hidden invisible ad-click scripts common on streaming sites.
* **Dark Reader Compatible:** Dynamically cleans up and forces rendering updates to prevent dark-mode ghost outlines.
* **Import/Export:** Back up your entire ruleset to a single `.json` file to move between devices.
* **100% Private:** Operates purely via `chrome.storage.local`. No analytics, no tracking, and zero external server communication.

## 🚀 Installation

### From Chrome Web Store
*(Link to Web Store will go here once published)*

### Manual Installation (Developer Mode)
1. Download or clone this repository.
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** in the top right corner.
4. Click **Load unpacked** and select the folder containing this extension's files.

## 🛠️ How to Use

1. Click the **Element Hider** icon in your browser toolbar.
2. Click **Enter Edit Mode**.
3. Move your mouse over the webpage. A dashed red box will highlight elements.
4. Click the element you wish to hide.
5. In the UI popup:
   * Select exactly which parent/child container you want to target.
   * (Optional) Check the **Enable** box to require specific features (like a specific link or text) to make the rule stricter.
   * Click **Apply Rule**.
6. The element is instantly hidden and will remain hidden on future visits.

## 🔒 Privacy
This extension collects **zero** data. All hiding rules are saved directly to your local hard drive using Chrome's native local storage API. Read the full [Privacy Policy](index.html).

## 📄 License
This project is open-source and available under the MIT License.
