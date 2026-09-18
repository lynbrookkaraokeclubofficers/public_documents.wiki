# Lynbrook Karaoke Club — New Member Intake System

The new member intake process relies on an automated workflow connecting **Google Forms**, **Google Sheets**, **Google Apps Script**, **Gmail**, and **Google Contacts**.

---

## 1. System Architecture & Components

### Form & Response Storage
* **Google Form:** The public registration form for prospective members.
* **`Responses 2026-2027` Sheet:** The raw target sheet linked to the Google Form. Every submission automatically creates a row with:
  * Submission timestamp
  * First & Last Name
  * Email Address & Alternate Email
  * Class Standing / Graduating Year
  * Mobile Phone Number
  * Go-To Karaoke Anthem
  * Participation & Vocal Confidence preferences

### Directory Master Tabs
* **`Members` Tab:** The consolidated master directory for active club members. Data is transferred here from the raw response sheet after being structured and enriched.
* **`Officers` Tab:** Holds directory records for club officers, including specific officer titles.

---

## 2. Google Apps Script Modules

### `Trigger.gs` — Real-Time Intake & Automated Email
Runs automatically via an **On Form Submit** installable trigger whenever a form response is submitted (`onFormSubmit(e)`):

* **Data Extraction:** Reads submitted responses directly from the form event object (`e`).
* **Grade Calculation:** Extracts the graduating class year (e.g., `2029` from *"Sophomore (Class of 2029)"*) and calls `getGradeLevelByGradYear()` from `Utils.gs`.
* **Master Appending:** Constructs a formatted array and appends the structured record to the **`Members`** tab.
* **Welcome Email Dispatch:** Calls `MailApp.sendEmail()` to send a confirmation email containing:
  * A recap of submitted registration details.
  * The official Discord server invite link.

---

### `Utils.gs` — Date & Academic Year Logic
* **`getCurrentSchoolYear()` & `getActiveSchoolStartYear()`:** Computes the active academic start year based on the current date (e.g., `2026` for the 2026–2027 school year).
* **`getGradeLevelByGradYear()`:** Maps a student's graduating class year against the active school year to yield their high school standing (*Freshman*, *Sophomore*, *Junior*, *Senior*, or *Graduated*).

---

### `ContactSync.gs` — Directory Management (`Karaoke Club Tools` Menu)
Adds a custom Google Sheets top-bar menu (**🎤 Karaoke Club Tools**) that runs manual batch directory syncs (`syncToGoogleContacts()`):

* **Email-Based Upsert:** Parses active records from **`Members`** and **`Officers`**, creating a map keyed by lowercase email address to prevent duplicate contact creation.
* **Update / Create:** Updates existing contacts in Google Contacts or creates missing entries.
* **Group Tagging:** Automatically categorizes contacts into Google Contact groups (e.g., `Member`, `Officers`, and class year labels like `2029`).
* **Automated Purge:** Compares Google Contacts against the active spreadsheet records and removes any contacts from Google Contacts that are no longer present in the spreadsheet.

---

## 3. End-to-End Workflow
[ Applicant Submits Google Form ]
               │
               ▼
   Logs to 'Responses 2026-2027'
               │
               ▼
    Trigger: onFormSubmit(e)
               │
      ├── Calculate Grade Standing (Utils.gs)
      ├── Append Structured Record to 'Members' Tab
      └── Dispatch Welcome Email + Discord Link (MailApp)
               │
               ▼
[ Manual Sync via 'Karaoke Club Tools' Menu ]
               │
               ▼
 Upsert Google Contacts & Apply Group Tags (ContactSync.gs)