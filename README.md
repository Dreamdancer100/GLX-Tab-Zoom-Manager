🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Tab Zoom Manager

### Your zoom level, remembered for every page.

*Saves the zoom of every web address and restores it automatically.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-Free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-tab-zoom-manager/)

---

## 📖 About GLX Tab Zoom Manager

### GLX Tab Zoom Manager: an individual zoom level for every website

GLX Tab Zoom Manager remembers the perfect zoom level for the websites you visit and applies it again automatically on your next visit. Perfect for high-resolution monitors, accessibility or complex web applications.

What makes it special: you not only set the zoom of every website, you can also organise your saved pages clearly, sort them into your own folders and keep important settings permanently.

### Smart storage down to the detail

Unlike conventional zoom extensions, this add-on remembers the zoom level per complete web address (including # anchors).

That is ideal for modern web applications such as ioBroker, smart home dashboards or web apps that control different views under the same domain via hash parameters (e.g. …/#tab-adapters and …/#tab-objects).

Every view gets exactly the zoom you want, independent of other pages of the same domain.

### 1. Automatic saving

Every change of the zoom level, whether via the add-on pop-up or the classic way with keyboard and mouse (Ctrl + mouse wheel), is detected and saved. Date and time of saving are recorded as well.

### 2. Live zoom pop-up with direct folder management

When the zoom changes, a pop-up appears with information on the current website and the zoom level set (e.g. 70 %).

Right in the pop-up you can:

- assign the saved page to an existing folder,
- create a new folder with the plus button,
- move the page into the selected folder immediately,
- apply changes to zoom levels that are already saved.

### 3. Convenient history and page management

The extended settings page gives you a complete overview of your saved websites. Even with 30, 40 or more saved pages you keep track.

- Search by page name or full web address.
- All saved websites with their zoom factor.
- Delete individual websites.
- Move saved pages to other folders afterwards.
- Edit zoom settings directly in the overview.
- See when each website was saved.

So you don't have to visit a website again to put it into another folder.

### 4. Your own folders for important websites

Organise your saved zoom settings just the way you like. Besides the built-in default folder General you can create as many folders as you want, for example:

- Smart Home
- ioBroker
- Nextcloud
- Administration
- Frequently used websites
- Personal favourites

The folder drop-down shows only the saved websites of the chosen folder. Every page can be moved or deleted individually.

Whole folders can be removed too; all websites and zoom settings stored in them are deleted as well. The default folder General always remains.

### 5. Smart automatic history cleanup

So that entries don't pile up over months, GLX Tab Zoom Manager offers an adjustable retention period:

- 1 week
- 2 weeks
- 3 weeks
- 4 weeks

The cleanup uses the saved dates and times.

Important: the automatic cleanup only affects the general storage area. Your own folders are protected and are never touched by the timed deletion.

So frequently visited websites are managed automatically while your permanently important pages stay.

### 6. Backup (import/export)

Back up all your zoom settings including folders and saved websites into one file with the export function. Ideal for backups, new installations or moving to another device. With the import function you restore your data at any time.

### 7. Modern design and individual settings

The add-on offers three designs:

- Light Theme: bright and clear.
- Dark Theme: a pleasant dark design.
- GLX Neon: futuristic design in the typical GLX neon look with glowing blue and turquoise accents.

The language can be set individually:

- German
- English
- Automatic, following the browser language.

### 8. Built-in help and settings

A detailed help page explains the features and how to use the add-on. The navigation takes you directly between settings and help at any time.

### Quick guide: this is how easy it is

- Click the extension icon in the Firefox toolbar.
- Set the zoom level with the + / − buttons; the page adapts immediately.
- GLX Tab Zoom Manager detects the change and informs you via the pop-up.
- If you like, assign the website to an existing or new folder right away.
- Your zoom setting is saved and applied again automatically on your next visit.

### Who is GLX Tab Zoom Manager for?

Developers, administrators, smart home users or regular internet users: anyone who regularly works with many different websites and prefers an individual view for each will appreciate this extension.

The separate storage is especially handy for complex web interfaces where different subpages of the same domain need different zoom levels.

---

## 📸 Overview & Screenshots

### 1️⃣ Set and save the zoom for the current page

<p align="center"><img src="screenshots/01-popup.jpg" alt="Set and save the zoom for the current page" width="850"></p>

### 2️⃣ Design, language and saved pages

<p align="center"><img src="screenshots/02-settings.jpg" alt="Design, language and saved pages" width="850"></p>

### 3️⃣ Folders, exceptions and backup

<p align="center"><img src="screenshots/03-folders.jpg" alt="Folders, exceptions and backup" width="850"></p>

---

## ✨ Features

- 🚀 **Zoom per address:** Saves an individual zoom level for every web address, including # sub-pages.
- 🧩 **Restores automatically:** The saved zoom is applied as soon as you open the address again.
- ⚙️ **Floating notice card:** When you change the zoom, a card in the page asks Save, Later or Never ask.
- 🔒 **Always readable:** The card keeps the same size no matter how far the page is zoomed.
- 📂 **Never ask:** Exclude a page for good and zoom it freely.
- ⚡ **Exclusion list:** All excluded addresses are listed in the settings, "Ask again" undoes it.
- 🎨 **Toolbar window:** Shows the state of the current page and lets you switch it back on.
- 🌍 **Works on special pages:** Where add-ons are not allowed in the page, the notice opens as a small window.
- 🛠️ **Access check:** If website access is missing, an "Allow access" button appears.
- 📊 **Three designs, two languages:** Light, dark and GLX Neon, German and English, built-in help.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of version **0.3.8** (2026-12-09).

### 🔎 Zoom per web address

- 🌐 Remembers its own zoom level for every **full web address**, including the `#` part. For example, different ioBroker views get different zoom levels.
- ⌨️ Change the zoom as usual with **Ctrl + Plus/Minus**, or in the toolbar window with **− / +** in 10 % steps from **10 % to 500 %**, plus "100 % ↺".
- ⚡ **New pages** are saved automatically in the folder "General".
- 💬 For a page that is already saved, a **card at the top right of the page** asks about the new value, with three buttons:

| Button | What happens |
|---|---|
| **Save** | The new zoom value is stored |
| **Later** | Nothing is saved now, you can do it later via the icon |
| **Never ask** | This address is left alone: nothing saved, nothing restored, no questions |

- 📂 In the card you can put the page into a folder right away or create a new folder.
- 📐 The toolbar window and the card always stay at **original size**, no matter how far the page is zoomed.
- 🪟 On pages where Firefox does not allow add-ons (e.g. `about:` pages), the notice appears as a small separate window.

### 📂 Folders and history

- 📁 **General** is the automatic history, plus as many **own folders** as you like. Own folders are protected from clean-up.
- 🔢 The folder drop-down shows the number of pages per folder.
- 🔍 **Search** by page name or address, filter by folder.
- 🕒 Every entry shows the **date and time** it was last saved.
- ✏️ Per page: change zoom, move, edit address, delete.
- 🧹 **Clean-up** after **1, 2, 3 or 4 weeks**, only in the General folder.
- 🗑️ "Delete all entries" (second click confirms), delete a folder with its content. General cannot be deleted.
- ↩️ Deleted pages are reset to 100 % in open tabs.
- 🔕 **"Without prompt"** section: all excluded addresses with date, "Ask again" undoes it, also right in the toolbar window.

### ⚙️ Settings

| Setting | Choice |
|---|---|
| Theme | **Light**, **Dark**, **GLX Neon** (default) |
| Language | **German**, **English** or automatic by browser language |
| Backup | Export and import pages, folders and settings as a **JSON file** |

- 🧭 Settings and help are linked at the top and bottom of the toolbar window.
- 🔓 If access to websites is missing, the window shows an "Allow access" button.
- 📦 Data from version 0.2.1 is moved into "General" automatically on first start.

<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Firefox

---

## 🆓 Free

Free of charge, no trial period and no licence to buy.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-tab-zoom-manager/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Tab Zoom Manager belongs to these GLX program groups:

**Firefox add-ons** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-firefox&type=repositories)
- [GLX Passwords](https://github.com/Dreamdancer100/GLX-Passwords) – Firefox password assistant for Nextcloud Passwords
- [GLX Retrieve](https://github.com/Dreamdancer100/GLX-Retrieve) – Firefox add-on to restore closed tabs
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox add-on that sends images to your Nextcloud

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
