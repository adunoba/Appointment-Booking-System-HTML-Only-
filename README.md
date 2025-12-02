# Simple HTML-Only Appointment Booking System Template

This project provides the core structural foundation for a client-facing appointment booking page, specifically tailored for an industry like a **Spa or Wellness Clinic**. It is built using **HTML5 exclusively**, demonstrating the necessary form elements and data collection points required for a booking process.

This template is designed to be highly customizable and ready for the addition of CSS for visual design and server-side code/JavaScript for full, interactive functionality.

## 📂 Project Structure

The project consists of one main file:

| Filename | Purpose | Key Content |
| :--- | :--- | :--- |
| **`booking.html`** | Appointment Booking Page | A structured, multi-step form to collect service, staff, date, time, and client contact details. |

## ✨ Features

* **Logical Three-Step Flow:** The booking process is clearly segmented using `<section>` elements (Service Selection, Time Selection, Personal Details) to guide the user.
* **Semantic Inputs:** Utilizes specialized HTML5 input types, such as `type="date"` for date selection and `type="tel"` for phone numbers, to enhance usability, especially on mobile devices.
* **Staff and Service Selection:** Includes structure for two-tiered service selection and staff preference, representing the complex data required for industry-specific bookings.
* **Essential Validation:** Uses the `required` attribute extensively to ensure users cannot submit the booking without providing critical information (name, email, service, date, time).
* **Policy Linkage:** Includes internal links and sections for important policies (e.g., cancellation policy) using anchor links (`#cancellation`).

## ⚠️ Limitations (HTML Only)

As this is a pure HTML project, it lacks the functional intelligence required for a real booking system:

1.  **No Styling:** The page is unstyled, relying on the browser's default appearance. Professional design and layout require **CSS**.
2.  **No Availability Check:** The dropdowns for staff, date, and time are **static**. There is no logic to check if a chosen time slot is actually available, if the staff member is working, or if the service duration fits the gap. This requires **JavaScript** and **server-side logic**.
3.  **Non-Functional Submission:** The form will not save the appointment. A **server-side script** (configured at the `action` endpoint `/process-booking`) is necessary to validate the booking, save it to a database, and send confirmation emails.
4.  **No Dynamic Filtering:** The "Specific Service" dropdown does not dynamically change based on the "Service Category" selection; this requires **JavaScript**.

## 🚀 Next Steps

To evolve this template into a functional and user-friendly booking system, the following steps are crucial:

1.  **Add CSS:** Create a stylesheet to implement a clean, calming design appropriate for a spa/wellness industry.
2.  **Add JavaScript:** Introduce client-side scripting to handle dynamic interactions, such as updating available time slots based on the selected service and date.
3.  **Implement Server-Side Logic:** Integrate a backend system and database to manage availability, process the submission, and handle email confirmations.
