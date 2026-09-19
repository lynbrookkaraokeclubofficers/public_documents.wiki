# 🎤 Lynbrook Karaoke Club — Master Database Overview

The [[Lynbrook Karaoke Club Master Database](https://docs.google.com/spreadsheets/d/1DuZN3aYGIpvY58eEIKmF3Xl_bsgsjYy0pjjBngnKGpo/edit?gid=1614496194&utm_source=gemini#gid=1614496194)](https://docs.google.com/spreadsheets/d/1DuZN3aYGIpvY58eEIKmF3Xl_bsgsjYy0pjjBngnKGpo/edit?gid=1614496194&utm_source=gemini#gid=1614496194) serves as the central record-keeping hub for the club. It handles raw form submissions, dynamically updates member information, stores officer contacts, and archives historic records across its dedicated sheet tabs.

---

## 📊 Overview of Sheet Tabs

* **`Responses 2026-2027`:** The raw response sheet linked directly to the registration Google Form. Every time a prospective member submits the form, a new entry is logged here with their timestamp, contact details, graduation class, favorite karaoke anthem, and participation preferences.
* **`Members`:** The consolidated, structured master directory for all active club members. Incoming entries from the raw form responses are automatically parsed, assigned dynamic grade standings (e.g., *Sophomore*), and added here to form the official roster.
* **`Officers`:** Stores contact information and leadership titles specifically for club officers to manage leadership privileges and sync officer groups.
* **`Graduated`:** Archives member records for past students who have graduated from high school, keeping active member lists clean while preserving historic club attendance data.
* **`Settings`:** Holds system configuration options, script preferences, Discord invite link variables, and metadata used by the automated Apps Script workflows.

---
# 🎤 Karaoke Club Tools Menu Breakdown

![alt](https://github.com/lynbrookkaraokeclubofficers/public_documents/blob/main/pics/GoogleSheetToolMenu.png)

The **🎤 Karaoke Club Tools** custom menu in your [[Lynbrook Karaoke Club Master Database](https://docs.google.com/spreadsheets/d/1DuZN3aYGIpvY58eEIKmF3Xl_bsgsjYy0pjjBngnKGpo/edit?gid=1614496194&utm_source=gemini#gid=1614496194)](https://docs.google.com/spreadsheets/d/1DuZN3aYGIpvY58eEIKmF3Xl_bsgsjYy0pjjBngnKGpo/edit?gid=1614496194&utm_source=gemini#gid=1614496194) provides four primary administrative functions:

* **Generate New School Year Form:** Automatically duplicates or builds a fresh Google Form registration instance tailored for the upcoming academic year, updating year-specific questions and linking the new responses tab to the spreadsheet.
* **Rollover Returning Members:** Processes active members from the previous academic year, updating their grade standing, shifting graduating seniors into the **`Graduated`** tab, and carrying over active returning students into the **`Members`** roster for the new term.
* **Sync to Google Contacts:** Reads member and officer directory records from the **`Members`** and **`Officers`** sheet tabs, checks existing entries to avoid duplicates, and creates or updates Google Contacts while assigning group labels (e.g., `Member`, `Officers`, `2029`).
* **Wipe Google Contacts:** A cleanup utility that removes or purges club contact labels/entries from Google Contacts when resetting directory lists between academic years or removing inactive members.