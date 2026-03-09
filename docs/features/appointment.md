# Appointment

## Book Appointment

**API URL:** `/appointment/appointments/`

### Field Details

| Field | Description |
|------|-------------|
| id | Unique Appointment ID |
| user | User who booked the appointment |
| availability | Doctor for appointment |
| time_slot | Selected time slot |
| price_setup | Price setup reference ID |
| date | Appointment date |
| is_follow_up | Indicates whether the appointment is a follow-up appointment |

---

## Fetch Available Doctors

**API URL:** `/appointment/availability/`

### Field Details

| Field | Description |
|------|-------------|
| id | Availability ID |
| user | User (Doctor in this case) details (id, username, full_name, email, phone, age, image, gender, address) |
| day | Day of the week |
| time_slots | List of available time slots |

---

## Fetch Pricing Details

**API URL:** `/appointment/price-setup/`

### Field Details

| Field | Description |
|------|-------------|
| id | Price Setup ID |
| type | Appointment type |
| type_display | Label for appointment type (Online / Onsite) |
| user | User (Doctor) details (id, full name) |
| cost | Appointment cost |

---

## User Workflow

1. The user sees a list of doctors with relevant information such as **availability, department, and pricing**.
2. The user selects a doctor.
3. The user chooses:
   - Appointment Date
   - Time
   - Appointment Type (Online / Onsite)
4. The user is shown **payment options**: Pay Now or Pay Later.
5. The user reviews the details and confirms the appointment booking.

---

## Screen Flow

**Doctor List Screen → Appointment Booking Screen → Payment Option Screen → Appointment Confirmation Screen**

### Doctor List Screen
**Shows**
- List of doctors (card view) with info such as full name, image, availability, department, pricing, etc.
- Search bar at the top to search for a doctor.

**Action**
- Tap **Book Appointment** → Navigate to **Appointment Booking Screen**

---

### Appointment Booking Screen
**Shows**
- Doctor information (image, name, speciality, etc.)
- Date picker
- Available time slots
- Appointment type selector (Online / Onsite)
- Price
- **Book Appointment** button at the bottom

**Action**
- Tap **Book Appointment** → Navigate to **Payment Option Screen**

---

### Payment Option Screen
**Shows**
- Payment options: **Pay Now / Pay Later**

**Action**
- Tap **Next** → Navigate to **Appointment Confirmation Screen**

---

### Appointment Confirmation Screen
**Shows**
- Appointment details
- Buttons: **Confirm** and **Edit**

**Action**
- Tap **Confirm** → Appointment is booked  
- Tap **Edit** → Navigate back to **Appointment Booking Screen**

# Appointment Screens

<div style="display: flex; flex-wrap: wrap; gap: 10px; justify-content: center;">

  <div style="text-align: center;">
    <img src="/img/img1.jpg" alt="Doctor List Screen" style="width:200px; height:350px; object-fit: cover;">
    <div>Doctor List Screen</div>
  </div>

  <div style="text-align: center;">
    <img src="/img/img2.jpg" alt="Appointment Booking Screen" style="width:200px; height:350px; object-fit: cover;">
    <div>Appointment Booking Screen</div>
  </div>

  <div style="text-align: center;">
    <img src="/img/img1.jpg" alt="Payment Option Screen" style="width:200px; height:350px; object-fit: cover;">
    <div>Payment Option Screen</div>
  </div>

  <div style="text-align: center;">
    <img src="/img/img2.jpg" alt="Appointment Summary Screen" style="width:200px; height:350px; object-fit: cover;">
    <div>Appointment Summary Screen</div>
  </div>

  <div style="text-align: center;">
    <img src="/img/img1.jpg" alt="Appointment Confirmation Screen" style="width:200px; height:350px; object-fit: cover;">
    <div>Appointment Confirmation Screen</div>
  </div>

</div>