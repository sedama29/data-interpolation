# Project Settings & Model Choice Popup - Complete Documentation

## Table of Contents
1. [Database Schema](#database-schema)
2. [Setting Keys Reference](#setting-keys-reference)
3. [Complete System Flow](#complete-system-flow)
4. [API Endpoints](#api-endpoints)
5. [Frontend Integration](#frontend-integration)
6. [Making Changes Guide](#making-changes-guide)

---

## Database Schema

### `project_settings` Table Structure

```sql
CREATE TABLE IF NOT EXISTS "project_settings" (
    "id" INTEGER PRIMARY KEY AUTOINCREMENT,
    "project_code" TEXT NOT NULL,
    "setting_key" TEXT NOT NULL,
    "setting_value" TEXT,
    "last_modified" DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(project_code, setting_key)
);
```

**Columns:**
- `id`: Auto-incrementing primary key
- `project_code`: Foreign key to `projects.project_code`
- `setting_key`: The name of the setting (see below for valid keys)
- `setting_value`: The value of the setting (stored as TEXT, can be any string)
- `last_modified`: Timestamp of last modification (format: `YYYY-MM-DD HH:MM:SS`)

**Constraints:**
- `UNIQUE(project_code, setting_key)`: Each project can only have one value per setting key
- Uses `INSERT OR REPLACE` to update existing settings

---

## Setting Keys Reference

### 1. `popup_disabled`
**Purpose:** Permanently disable the model choice popup for a project

**Valid Values:**
- `'true'`: Popup is disabled (owner chose "use_classified")
- `NULL` or not set: Popup is enabled (default)

**When Set:**
- Set to `'true'` when owner chooses `use_classified` option
- Never automatically reset (permanent choice)

**Example:**
```sql
INSERT OR REPLACE INTO project_settings (project_code, setting_key, setting_value, last_modified)
VALUES ('ABC', 'popup_disabled', 'true', '2025-12-11 22:07:07');
```

**To Re-enable (Manual):**
```sql
DELETE FROM project_settings 
WHERE project_code = 'ABC' AND setting_key = 'popup_disabled';
```

---

### 2. `next_model_choice_popup_date`
**Purpose:** Stores the next date when the popup should appear

**Valid Values:**
- Date string in format: `'YYYY-MM-DD'` (e.g., `'2026-01-10'`)
- `NULL` or not set: Will be calculated as `project_start + 30 days` on first check

**When Set:**
- **Initial:** Calculated as `project_start + 30 days` when project is created/updated (if project is already 30+ days old)
- **After "continue_poc":** Set to `current_date + 30 days` when owner chooses to continue using existing model
- **After "use_classified":** Not set (popup is disabled instead)

**Example:**
```sql
INSERT OR REPLACE INTO project_settings (project_code, setting_key, setting_value, last_modified)
VALUES ('ABC', 'next_model_choice_popup_date', '2026-01-10', '2025-12-11 19:41:20');
```

**To Trigger Popup Immediately (Testing):**
```sql
UPDATE project_settings 
SET setting_value = date('now', '-1 day'), last_modified = datetime('now')
WHERE project_code = 'ABC' AND setting_key = 'next_model_choice_popup_date';
```

---

### 3. `model_choice_preference`
**Purpose:** Stores the owner's choice for model training

**Valid Values:**
- `'use_classified'`: Owner wants to train new model with verified classified images
- `'continue_poc'`: Owner wants to continue using existing model (POC or source model)

**When Set:**
- Set when owner submits their choice via the popup
- Stored for record-keeping (not used for popup logic)

**Example:**
```sql
INSERT OR REPLACE INTO project_settings (project_code, setting_key, setting_value, last_modified)
VALUES ('ABC', 'model_choice_preference', 'use_classified', '2025-12-11 22:07:07');
```

---

## Complete System Flow

### Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROJECT CREATION/UPDATE                      │
│  (When project_start is set and project is 30+ days old)       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Initialize next_model_choice_popup_date = project_start + 30   │
│  (Only if project is already eligible)                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              USER OPENS PROJECT (Frontend)                      │
│  - Project dropdown changes                                     │
│  - checkModelChoicePopup() is called                            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│         GET /check_model_choice_popup (Backend)                 │
│  Parameters: project_code, user_email, trigger_date (optional)  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CHECK 1: User is Owner?                       │
│  Query: project_members WHERE user_email=? AND project_code=?   │
│  AND role='owner' AND status=1                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
              YES   │               │   NO
                    │               │
                    ▼               ▼
        ┌───────────────┐   ┌──────────────────┐
        │ Continue      │   │ Return:          │
        │               │   │ show_popup=false │
        │               │   │ reason="not owner"│
        └───────┬───────┘   └──────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CHECK 2: Popup Disabled?                      │
│  Query: project_settings WHERE setting_key='popup_disabled'     │
│  AND setting_value='true'                                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
              NO    │               │   YES
                    │               │
                    ▼               ▼
        ┌───────────────┐   ┌──────────────────┐
        │ Continue      │   │ Return:          │
        │               │   │ show_popup=false │
        │               │   │ reason="disabled"│
        └───────┬───────┘   └──────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│              CHECK 3: Project Age >= 30 Days?                  │
│  Calculate: project_start + 30 days                             │
│  Compare: current_date >= (project_start + 30 days)             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
              YES   │               │   NO
                    │               │
                    ▼               ▼
        ┌───────────────┐   ┌──────────────────┐
        │ Continue      │   │ Return:          │
        │               │   │ show_popup=false │
        │               │   │ reason="< 30 days"│
        └───────┬───────┘   └──────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│         CHECK 4: Get next_model_choice_popup_date               │
│  Query: project_settings WHERE setting_key=                     │
│  'next_model_choice_popup_date'                                 │
│  If NULL: Calculate as project_start + 30 days                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│          CHECK 5: Current Date >= Next Popup Date?              │
│  Compare: current_date >= next_model_choice_popup_date          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
              YES   │               │   NO
                    │               │
                    ▼               ▼
        ┌───────────────┐   ┌──────────────────┐
        │ SHOW POPUP    │   │ Return:          │
        │               │   │ show_popup=false │
        │               │   │ reason="not yet" │
        └───────┬───────┘   └──────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│              Frontend: Display Popup                             │
│  - Show model choice options                                    │
│  - Display project info and source model name                   │
│  - Show warning if no verified images                            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              USER SELECTS CHOICE                                 │
│  Option 1: "use_classified"                                     │
│  Option 2: "continue_poc"                                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
        ┌───────────┘               └───────────┐
        │                                         │
        ▼                                         ▼
┌──────────────────────┐              ┌──────────────────────┐
│  use_classified      │              │  continue_poc        │
└──────────┬───────────┘              └──────────┬───────────┘
           │                                     │
           ▼                                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  POST /handle_model_choice (Backend)                            │
│  Body: {choice, project_code, user_email}                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
        ┌───────────┘               └───────────┐
        │                                         │
        ▼                                         ▼
┌──────────────────────┐              ┌──────────────────────┐
│  use_classified      │              │  continue_poc        │
│  BRANCH              │              │  BRANCH              │
└──────────┬───────────┘              └──────────┬───────────┘
           │                                     │
           ▼                                     ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Set popup_disabled = 'true'                                 │
│  2. Store model_choice_preference = 'use_classified'            │
│  3. Get verified bins (verify_status='verified')                 │
│  4. Get images from verified bins                                │
│  5. Filter out utility classes:                                │
│     - detritus                                                   │
│     - unclassified                                               │
│     - cannot_be_classified                                       │
│  6. Copy images to training_data/{project}/{class}/            │
│  7. Update class_details.training_ready                           │
│  8. Set projects.status = 0 (needs training)                    │
│  9. Set projects.source_model_project_code = NULL              │
│  10. Commit transaction                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  Return: {message, choice, action, popup_disabled, ...}         │
└─────────────────────────────────────────────────────────────────┘
```

---

## API Endpoints

### 1. GET `/check_model_choice_popup`

**Purpose:** Check if the model choice popup should be displayed

**Query Parameters:**
- `project_code` (required): Project code to check
- `user_email` (required): Email of the current user
- `trigger_date` (optional): Date string in `YYYY-MM-DD` format for testing

**Response (show_popup = false):**
```json
{
  "show_popup": false,
  "reason": "User is not project owner" | "Popup disabled" | "Project is less than 1 month old" | "Popup date not reached yet",
  "days_until_eligible": 15,  // Only if project < 30 days old
  "days_until_popup": 5,      // Only if date not reached
  "next_popup_date": "2026-01-10"  // Only if date not reached
}
```

**Response (show_popup = true):**
```json
{
  "show_popup": true,
  "project_code": "ABC",
  "project_title": "ABC Project",
  "source_model_project_code": "HRI",  // or null
  "has_verified_images": true,
  "verified_bins_count": 19,
  "project_age_days": 45
}
```

**Backend Logic:**
1. Verify user is project owner
2. Check if popup is disabled (`popup_disabled = 'true'`)
3. Verify project is at least 30 days old
4. Get or calculate `next_model_choice_popup_date`
5. Check if current date >= next popup date
6. Return popup data if all checks pass

---

### 2. POST `/handle_model_choice`

**Purpose:** Process the owner's model choice

**Request Body:**
```json
{
  "choice": "use_classified" | "continue_poc",
  "project_code": "ABC",
  "user_email": "owner@example.com"
}
```

**Response (use_classified):**
```json
{
  "message": "Choice saved. Copied 13226 verified images from 19 bin(s) to training data. Project status set to 'needs training'. This notification will not appear again.",
  "choice": "use_classified",
  "action": "retrain_with_classified",
  "popup_disabled": true,
  "images_copied": 13226,
  "bins_processed": 19,
  "classes_updated": 15
}
```

**Response (continue_poc):**
```json
{
  "message": "Choice saved. Project will continue using the existing HRI model. You will be reminded about this choice on 2026-01-10.",
  "choice": "continue_poc",
  "action": "continue_poc",
  "next_popup_date": "2026-01-10",
  "source_model": "HRI"
}
```

**Backend Logic (use_classified):**
1. Verify user is project owner
2. Store `model_choice_preference = 'use_classified'`
3. Set `popup_disabled = 'true'`
4. Get all verified bins (`verify_status = 'verified'`)
5. Get all images from verified bins
6. Filter out utility classes
7. Copy images to `/home/sedama.admin/training_data/{project_code}/{class_name}/`
8. Update `class_details.training_ready` (1 if >= 10 images, else 0)
9. Set `projects.status = 0` (needs training)
10. Set `projects.source_model_project_code = NULL`
11. Commit transaction

**Backend Logic (continue_poc):**
1. Verify user is project owner
2. Store `model_choice_preference = 'continue_poc'`
3. Set `next_model_choice_popup_date = current_date + 30 days`
4. Get source model name from `projects.source_model_project_code`
5. Commit transaction

---

## Frontend Integration

### JavaScript Functions

#### `checkModelChoicePopup(triggerDate = null)`
- **Location:** `templates/js/script.js`
- **Called:** When project dropdown changes
- **Flow:**
  1. Get selected project from dropdown
  2. Get current user email
  3. Call `/check_model_choice_popup` API
  4. If `show_popup = true`, call `showModelChoicePopup(data)`

#### `showModelChoicePopup(popupData)`
- **Location:** `templates/js/script.js`
- **Purpose:** Display the popup with project information
- **Sets:**
  - Project title and code
  - Source model name (e.g., "HRI model")
  - Warning if no verified images
  - Radio button defaults

#### `submitModelChoice()`
- **Location:** `templates/js/script.js`
- **Called:** When user clicks "Submit Choice" button
- **Flow:**
  1. Get selected radio button value
  2. Call `/handle_model_choice` API
  3. Display success message using `showCustomAlert()`
  4. Close popup

### HTML Structure

**Popup Element:** `#modelChoicePopup`
- Located in `templates/index.html`
- Hidden by default (`display: none`)
- Contains:
  - Project info display (`#modelChoiceProjectInfo`)
  - Warning message (`#modelChoiceWarning`)
  - Radio buttons for choices
  - Submit and Close buttons

---

## Making Changes Guide

### Adding a New Setting Key

**Step 1:** Decide on the setting key name (e.g., `'custom_setting'`)

**Step 2:** Add logic to set the value:
```python
cursor.execute("""
    INSERT OR REPLACE INTO project_settings (project_code, setting_key, setting_value, last_modified)
    VALUES (?, ?, ?, ?)
""", (project_code, 'custom_setting', 'value_here', datetime.now().strftime('%Y-%m-%d %H:%M:%S')))
```

**Step 3:** Add logic to read the value:
```python
cursor.execute("""
    SELECT setting_value FROM project_settings 
    WHERE project_code = ? AND setting_key = 'custom_setting'
""", (project_code,))
result = cursor.fetchone()
custom_value = result[0] if result else None
```

### Modifying Popup Trigger Logic

**File:** `main.py`, function `check_model_choice_popup()`

**Current Logic:**
1. Check user is owner
2. Check popup not disabled
3. Check project age >= 30 days
4. Check current date >= next popup date

**To Change:**
- Modify the date calculation (line ~824)
- Change the 30-day requirement (line ~813)
- Add additional checks before returning `show_popup = true`

### Modifying Image Copy Logic

**File:** `main.py`, function `handle_model_choice()`, `use_classified` branch

**Current Behavior:**
- Copies images from verified bins
- Filters out: `detritus`, `unclassified`, `cannot_be_classified`
- Source: `/home/sedama.admin/data/classes/{project}/{year}/{month}/{class}/{file}`
- Destination: `/home/sedama.admin/training_data/{project}/{class}/{file}`

**To Change:**
- Modify `skip_classes` set (line ~1005) to add/remove utility classes
- Change source/destination paths (lines ~1039-1064)
- Modify file extension handling (lines ~1043-1055)

### Modifying Project Status Updates

**File:** `main.py`, function `handle_model_choice()`, `use_classified` branch

**Current Behavior:**
- Sets `projects.status = 0` (needs training)
- Sets `projects.source_model_project_code = NULL`

**To Change:**
- Modify the UPDATE query (lines ~1121-1125)
- Add additional status updates if needed

### Testing Changes

**1. Test Popup Trigger:**
```sql
-- Set next popup date to yesterday
UPDATE project_settings 
SET setting_value = date('now', '-1 day'), last_modified = datetime('now')
WHERE project_code = 'ABC' AND setting_key = 'next_model_choice_popup_date';
```

**2. Re-enable Popup:**
```sql
DELETE FROM project_settings 
WHERE project_code = 'ABC' AND setting_key = 'popup_disabled';
```

**3. Check Current Settings:**
```sql
SELECT * FROM project_settings WHERE project_code = 'ABC';
```

**4. Manual API Testing:**
```javascript
// In browser console
const response = await fetch('/plankton_classifier/check_model_choice_popup?project_code=ABC&user_email=owner@example.com');
const data = await response.json();
console.log(data);
```

---

## Database Queries Reference

### View All Settings for a Project
```sql
SELECT * FROM project_settings WHERE project_code = 'ABC';
```

### View Specific Setting
```sql
SELECT setting_value FROM project_settings 
WHERE project_code = 'ABC' AND setting_key = 'popup_disabled';
```

### Delete a Setting
```sql
DELETE FROM project_settings 
WHERE project_code = 'ABC' AND setting_key = 'popup_disabled';
```

### Update a Setting
```sql
UPDATE project_settings 
SET setting_value = 'new_value', last_modified = datetime('now')
WHERE project_code = 'ABC' AND setting_key = 'custom_setting';
```

### Initialize Next Popup Date
```sql
INSERT OR IGNORE INTO project_settings (project_code, setting_key, setting_value, last_modified)
VALUES ('ABC', 'next_model_choice_popup_date', '2026-01-10', datetime('now'));
```

---

## Common Scenarios

### Scenario 1: Project Owner Wants to Re-enable Popup
```sql
DELETE FROM project_settings 
WHERE project_code = 'ABC' AND setting_key = 'popup_disabled';
```

### Scenario 2: Trigger Popup Immediately (Testing)
```sql
UPDATE project_settings 
SET setting_value = date('now', '-1 day'), last_modified = datetime('now')
WHERE project_code = 'ABC' AND setting_key = 'next_model_choice_popup_date';
```

### Scenario 3: Reset Popup to 30 Days from Now
```sql
UPDATE project_settings 
SET setting_value = date('now', '+30 days'), last_modified = datetime('now')
WHERE project_code = 'ABC' AND setting_key = 'next_model_choice_popup_date';
```

### Scenario 4: Check Why Popup Isn't Showing
```sql
-- Check all relevant settings
SELECT setting_key, setting_value, last_modified 
FROM project_settings 
WHERE project_code = 'ABC';

-- Check project start date
SELECT project_code, project_start, status, source_model_project_code 
FROM projects 
WHERE project_code = 'ABC';

-- Check user role
SELECT user_email, role, status 
FROM project_members 
WHERE project_code = 'ABC' AND user_email = 'owner@example.com';
```

---

## Summary

**Setting Keys:**
1. `popup_disabled` - Permanently disable popup (`'true'` or not set)
2. `next_model_choice_popup_date` - Next popup date (`'YYYY-MM-DD'` format)
3. `model_choice_preference` - Owner's choice (`'use_classified'` or `'continue_poc'`)

**Key Points:**
- Popup only shows to project owners
- Popup requires project to be 30+ days old
- Popup respects `next_model_choice_popup_date`
- Choosing "use_classified" permanently disables popup
- Choosing "continue_poc" reschedules popup for 30 days later
- All settings use `INSERT OR REPLACE` for updates

**Files to Modify:**
- Backend: `main.py` (lines ~750-1200)
- Frontend: `templates/js/script.js` (lines ~117-270)
- HTML: `templates/index.html` (popup structure)

