# Medication

## Upload Medication

**API URL:** `baseURL/api/self/own/medications/create`

### Field Details

| Field | Description |
|-------|-------------|
| medicine_name | Name of medicine (e.g Paracetamol) |
| medication_strength | Strength of Medicine (e.g 500mg) |
| medication_days | Number of days to consume (e.g 5 days) |
| medication_frequency | How often medicine should be taken (e.g Once daily) |
| medication_instruction | Instruction for taking medicine (e.g After meal) |
| medication_notes | Additional notes about medicine (e.g Avoid Sunlight) |
| file | Upload Prescription file or image |

---

## Fetch Current Medication

**API URL:** `baseURL/api/medications`

This gives the list of current medicines being taken if any. The fields are the same as provided while uploading the medicine.

---

## User Workflow

1. The user sees a screen with an icon/button labeled “Add Medicine” on the top followed by a list of current medications with information such as name, strength, frequency, notes, etc.  
   - If no previous medications are there, just a message “No Medications found” is shown on the screen instead of the list.
2. The user is navigated to the Upload Medication Screen where a user sees a screen with input fields/form for the required fields when tapping on the “Add Medicine” button/icon.
3. The user enters the medicine details along with the prescription file or image.
4. The user uploads the medication details by tapping the Upload button after filling in the required information.
5. The user is navigated back to the Current Medication Screen after the medicine is uploaded.

---

## Screen Flow

**Current Medication Screen → Upload Medication Screen → Current Medication Screen**

### Current Medication Screen

**Shows:**
- A screen with an “Add Medicine” button at the top followed by a list of current medications.
- If there are no current medications, show a meaningful message informing the user.

**Action**
- Tap “Add Medicine” button → Navigate to Upload Medication Screen to add the medication

---

### Upload Medication Screen

**Shows:**
- A screen with a form for necessary details to be uploaded
- “Upload” button at the bottom

**Action**
- Fill necessary details and tap Upload → The medicine details are uploaded and the user is navigated to the Current Medication Screen where the user can see the list of uploaded medicines.