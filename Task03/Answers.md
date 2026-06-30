# Task 3 – Booking Funnel Tracking & Google Ads Conversion

## 1. Tracking Funnel Drop-off Between Booking Steps

The booking form consists of three steps:

1. Select Clinic Location & Specialty
2. Enter Patient Details
3. Confirm Booking

Since this is a custom multi-step form, Google Tag Manager (GTM) *cannot automatically detect* when a user completes each step.

To enable accurate funnel tracking, the *front-end developer* must trigger a window.dataLayer.push() event whenever a user successfully completes a step. GTM listens for these custom events and sends them to Google Analytics 4 (GA4).

---

## Step 1 – Select Clinic & Specialty

### GTM Trigger

- Trigger Type: *Custom Event*
- Event Name: booking_step_complete
- Condition: step_number = 1

### dataLayer Push

json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Mumbai",
  "specialty": "Orthopaedics"
}


---

## Step 2 – Enter Patient Details

### GTM Trigger

- Trigger Type: *Custom Event*
- Event Name: booking_step_complete
- Condition: step_number = 2

### dataLayer Push

json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "Mumbai",
  "patient_name": "Ram",
  "phone_provided": true,
  "preferred_date": "2026-07-10"
}


---

## Step 3 – Confirm Booking

### GTM Trigger

- Trigger Type: *Custom Event*
- Event Name: booking_step_complete
- Condition: step_number = 3

### dataLayer Push

json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmation",
  "clinic_location": "Mumbai",
  "specialty": "Orthopaedics",
  "booking_status": "confirmed"
}


---

## Final Booking Completed Event

### GTM Trigger

- Trigger Type: *Custom Event*
- Event Name: booking_completed

### dataLayer Push

json
{
  "event": "booking_completed",
  "booking_id": "BK123456",
  "clinic_location": "Mumbai",
  "specialty": "Orthopaedics",
  "appointment_date": "2026-07-10"
}


---

# GA4 Funnel Exploration

The booking journey will be configured in *GA4 → Explore → Funnel Exploration* using the following steps:

 Funnel Step        Event 

 Step 1            booking_step_complete where step_number = 1 
 Step 2            booking_step_complete where step_number = 2 
 Step 3            booking_step_complete where step_number = 3 
Booking Completed   booking_completed 


---

# Google Ads Conversion

## Conversion to Import

*Event Name:* booking_completed

### Why this conversion?

I would import the *booking_completed* event into Google Ads because it represents a successfully completed appointment booking, which is the primary business objective for OrthoNow.

Other tracked events such as:

- call_now_click
- whatsapp_click
- booking_step_complete

indicate user interest or engagement but do not confirm that a booking was completed.

Using booking_completed as the conversion event allows Google Ads to optimize campaigns for actual business outcomes rather than intermediate actions, improving lead quality and return on ad spend (ROAS).

---

