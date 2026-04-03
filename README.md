# AuraCare: Health Appointment & Triage Interface

This project contains a two-part frontend interface for **AuraCare**, a modern healthcare platform. It features an **Appointment Wizard** for patients and a **Triage Board** for medical practitioners. Built with **Tailwind CSS**, it utilizes a "Vitality" design language characterized by soft gradients, glassmorphism, and a nature-inspired color palette.

---

## 🚀 Features

### 1. Appointment Wizard (Patient Side)
* **Multi-step Flow:** Guided 3-step process for booking appointments.
* **Doctor Selection:** Rich doctor profiles featuring experience years, ratings, and specialty tags.
* **Asymmetric Layout:** A sticky selection summary sidebar that updates as the user progresses.
* **Availability Status:** Real-time visual cues for doctor availability (e.g., "Next: 2PM").

### 2. Triage Board (Doctor Side)
* **Kanban Workflow:** Manage patient flow through "Waiting," "In Progress," and "Completed" columns.
* **Live Vitals Tracking:** Consultation cards display real-time data like Heart Rate (BPM) and Blood Oxygen (SpO2).
* **Patient Status Tags:** Quick-glance indicators for "Checked In," "Arriving," or "ETA."
* **Search & Filter:** Global search bar for quick access to patient records and symptoms.

---

## 🎨 Design System

The interface uses a custom "Aura" theme defined in the Tailwind configuration:

| Category | Details |
| :--- | :--- |
| **Typography** | **Headline:** Plus Jakarta Sans | **Body:** Manrope |
| **Colors** | **Primary:** Nature Green (#486730) | **Surface:** Soft Cream (#fbfbe2) |
| **Effects** | Glassmorphism (Backdrop blur), "Vitality Orbs" (Atmospheric background gradients) |
| **Icons** | Material Symbols Outlined |

---

## 🛠️ Technical Stack

* **HTML5/CSS3:** Semantic structure and custom glassmorphism styles.
* **Tailwind CSS:** Utility-first styling via CDN with a heavily customized `tailwind.config`.
* **Google Fonts:** Integration of *Plus Jakarta Sans* and *Manrope*.
* **Material Symbols:** High-quality, variable-weight iconography.

---

## 📁 File Structure

The provided code contains two distinct document structures:
1.  **``**: The patient-facing scheduling interface.
2.  **``**: The medical professional's dashboard.

---

## ⚙️ Setup Instructions

1.  **Copy the code:** Save the provided HTML into a file (e.g., `index.html`).
2.  **External Assets:** The project relies on external CDNs for Tailwind and Fonts. Ensure you have an active internet connection.
3.  **Images:** The profile pictures use `googleusercontent.com` placeholders. In a production environment, replace these with your local assets or API-driven URLs.
4.  **View:** Open the file in any modern web browser. The design is responsive and includes specific mobile navigation via a floating bottom pill bar.

---

## 📝 License
This UI concept is designed for modern healthcare applications with a focus on serene, user-centric experiences. Use it as a foundation for medical booking or health-tracking SaaS platforms.
