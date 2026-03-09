# Medication

## Upload Medication

**API URL:** `/api/self/own/medications/create`

### Field Details

| Field | Description |
|------|-------------|
| medicine_name | Name of medicine (e.g. Paracetamol) |
| medication_strength | Strength of medicine (e.g. 500mg) |
| medication_days | Number of days to consume (e.g. 5 days) |
| medication_frequency | How often medicine should be taken (e.g. Once daily) |
| medication_instruction | Instruction for taking medicine (e.g. After meal) |
| medication_notes | Additional notes about medicine (e.g. Avoid sunlight) |
| file | Upload prescription file or image |

---

## Fetch Current Medication

**API URL:** `/api/medications`

### Field Details

| Field | Description |
|------|-------------|
| medicine_name | Name of medicine |
| medication_strength | Strength of medicine |
| medication_days | Number of days the medicine should be taken |
| medication_frequency | Frequency of medicine intake |
| medication_instruction | Instructions for taking the medicine |
| medication_notes | Additional notes about the medicine |
| file | Uploaded prescription file or image |

---

## User Workflow

1. The user sees a screen showing the **current medications list**.
2. If medications exist, they are displayed with details such as **name, strength, frequency, and notes**.
3. If no medications are available, a message **"No Medications Found"** is displayed.
4. The user taps the **Add Medicine** button.
5. The user is navigated to the **Upload Medication Screen**.
6. The user fills in the medication details and uploads the **prescription file or image**.
7. The user taps **Upload** to submit the medication details.
8. After uploading, the user is navigated back to the **Current Medication Screen**, where the updated medication list is displayed.

---

## Screen Flow

**Current Medication Screen → Upload Medication Screen → Current Medication Screen**

---

### Current Medication Screen

**Shows**
- **Add Medicine** button at the top
- List of current medications including:
  - Medicine name
  - Strength
  - Frequency
  - Notes
- If no medications exist, show the message **"No Medications Found"**

**Action**
- Tap **Add Medicine** → Navigate to **Upload Medication Screen**

---

### Upload Medication Screen

**Shows**
- Form with fields for:
  - Medicine Name
  - Medicine Strength
  - Number of Days
  - Frequency
  - Instructions
  - Notes
  - Prescription file upload
- **Upload** button at the bottom

**Action**
- Fill in the required details and tap **Upload** → Medication is uploaded and the user is navigated back to the **Current Medication Screen**