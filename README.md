# Website-Highlight-Saver-Chrome-Extension
Website Highlight Saver Chrome Extension

## What does this extension do?

This Chrome extension lets you save important text from any website.

Simply select some text on a webpage, click **"Save Highlight?"**, and the text will be saved on your computer. You can view all your saved highlights anytime by clicking the extension icon in Chrome.

---

# Features

* Highlight text on any webpage
* Save highlights locally on your computer
* View all saved highlights in one place
* Delete highlights you no longer need
* *(Optional)* Generate an AI summary of all saved highlights

---

# How to Run the Project

## Step 1: Download or Clone the Project

If you received this project as a ZIP file:

* Extract the ZIP file to a folder on your computer.

If you're using Git:

```bash
git clone {repository url}
```

---

## Step 2: Open the Project in VS Code

1. Open **Visual Studio Code (VS Code)**.
2. Click **File → Open Folder**.
3. Select the **text-highlighter-extension** folder.

No additional installation or setup is required.

---

## Step 3: Load the Extension in Google Chrome

1. Open **Google Chrome**.
2. In the address bar, type:

```
chrome://extensions/
```

3. Press **Enter**.
4. Turn on **Developer Mode** using the switch in the top-right corner.
5. Click **Load unpacked**.
6. Select the **text-highlighter-extension** folder.

The extension is now installed and ready to use.

---

# How to Use the Extension

## Saving a Highlight

1. Open any website (for example, a news article or blog).
2. Select the text you want to save.
3. A small button saying **"Save Highlight?"** will appear near your selection.
4. Click the button.
5. Your highlight is now saved.

---

## Viewing Saved Highlights

1. Click the extension icon in the Chrome toolbar (top-right corner).
2. A popup will open.
3. You will see a list of all your saved highlights.
4. Scroll to view older highlights if needed.

---

## Deleting a Highlight

1. Open the extension popup.
2. Find the highlight you want to remove.
3. Click the **Delete** button next to it.
4. The highlight will be removed immediately.

---

# Where Are the Highlights Stored?

All highlights are stored locally using Chrome's built-in storage.

This means:

* Your highlights stay on your computer.
* No data is sent to any external server.
* Highlights remain available even after closing Chrome.

---

# Optional AI Summary

An optional **Summarize** button can generate a short summary of all saved highlights.

To use this feature:

* Connect the extension to a backend service.
* The backend securely communicates with the OpenAI API.
* The generated summary is displayed in the popup.

> **Note:** For security reasons, the OpenAI API key should never be stored directly inside the Chrome extension.

---

# Technologies Used

* HTML
* CSS
* JavaScript
* Chrome Extension Manifest V3
* Chrome Storage API

---

# Troubleshooting

**The extension doesn't appear in Chrome**

* Make sure **Developer Mode** is enabled.
* Click **Load unpacked** again and select the correct project folder.

**The "Save Highlight?" button doesn't appear**

* Refresh the webpage after installing the extension.
* Make sure you have selected some text.

**Saved highlights are not showing**

* Save a new highlight first.
* Then click the extension icon to view the saved list.

---

# License

This project is intended for learning and demonstration purposes.
