# Leads Tracker Chrome Extension

A lightweight Chrome extension designed to quickly save, store, and manage URL leads and text inputs directly from your browser. 

## Features

- **Save Current Tab:** One-click button (`SAVE TAB`) using the Chrome Tabs API to grab and save the URL of your active browser tab.
- **Manual Lead Entry:** Type or paste custom URLs/notes into the input field and save them instantly.
- **Persistent Storage:** Uses browser `localStorage` so your saved leads remain intact even after closing the browser.
- **Quick Clear:** Double-click the delete button to clear all saved leads from storage in one action.
- **Clickable Links:** Displays all saved entries as clean, clickable links that open in a new browser tab (`target="_blank"`).

## Usage Instructions

1. **Save Active Tab:** Click the **SAVE TAB** button to automatically add the page you are currently viewing to your leads list.
2. **Add Custom Lead:** Enter a URL or note into the text field and click **SAVE INPUT**.
3. **Delete All Leads:** Double-click the **DELETE ALL** button to clear your saved list.

## Core Tech Stack

- **JavaScript (ES6+)**
- **Chrome Extension API (`chrome.tabs`)**
- **HTML5 / CSS3**
- **Browser LocalStorage API**
