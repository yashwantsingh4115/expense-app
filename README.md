# 💰 Expense Tracker for Mac

A lightweight, native expense tracker that opens from any screen with one shortcut: **⌥ Option + ⌘ Command + E**

### [⬇️ Download for macOS](https://github.com/yashwantsingh4115/expense-app/releases/latest/download/ExpenseTracker.dmg)

Requires macOS 13 or later.

`Swift` · `SwiftUI` · `macOS` · `Bash` · `GitHub Releases`

## 🎯 Why I built it

Logging a small expense should take seconds. This app is one shortcut away from any screen, keeps data on the user's own Mac and needs no account.

## ✨ Features

- **Instant access:** open or hide the app with a global shortcut
- **Income and expenses:** add, edit, duplicate and delete entries, with undo
- **Sheets:** keep separate accounts and transfer money between them
- **Categories:** built-in and custom, with icons
- **Find anything:** search, filter and sort your entries
- **Budgets:** set a monthly limit and track your progress
- **Excel export:** open your data in Excel or Numbers
- **Backup and import:** keep a copy of your data, including in iCloud Drive
- **In-app updates:** new versions are offered inside the app

### ⭐ Pro

The free version includes 2 sheets. Pro adds more sheets, Reports, Print and Touch ID lock. Activate it in **Settings → Pro** with your email and license key.

## 📦 Installation

1. Download **ExpenseTracker.dmg** and open it.
2. Double-click the app.
3. Click **Install** in the installer window.
4. Press **⌥ + ⌘ + E** to start tracking.

### If macOS blocks the app

This app is not yet notarized by Apple, so macOS may warn you the first time.

1. Click **Done** (not *Move to Trash*).
2. Open **System Settings → Privacy & Security**.
3. Scroll down and click **Open Anyway**.

Only do this if you downloaded the app from this repository.

## 🛠️ Under the hood

| Area | Approach |
|---|---|
| UI | Native SwiftUI interface with a dark, sidebar-based layout |
| Access | Global keyboard shortcut and menu bar icon |
| Storage | Local files on the user's Mac, with no database server |
| Distribution | DMG with a custom animated installer, published through GitHub Releases |
| Updates | Signed updates, so the app only installs releases signed with the developer's key |
| Licensing | Offline license keys tied to the user's email |

## 🗺️ Roadmap

- [ ] Apple notarization
- [ ] Support and testing on more Macs
- [ ] Screenshots and a demo video

## 🔒 Your data

Your expenses are stored on your own Mac, in `Documents/KharchaTracker`. The app connects to GitHub to check for updates.

## 🐞 Found a problem?

[Open an issue](https://github.com/yashwantsingh4115/expense-app/issues) and describe what happened. A screenshot helps.

---

Made by [Yashwant Singh](https://github.com/yashwantsingh4115)
