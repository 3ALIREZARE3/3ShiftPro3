# 🏥 3ShiftPro3 | Medical Intern Organizer

**Developed by:** Alireza Zare  
**Contact:** [3alirezare3@gmail.com](mailto:3alirezare3@gmail.com)  
**Version:** 3.5 (Pro Edition)

---

## 📝 Overview
**3ShiftPro3** is a high-performance, lightweight web application designed to simplify the complex task of scheduling medical interns. Built with a focus on usability and precision, it allows department coordinators to manage shifts across multiple hospital positions while strictly enforcing staffing rules and safety constraints.

---

## ✨ Key Features

### 1. Smart Grid & Day Tagging
*   **Custom Positions:** Add and name your own hospital departments (e.g., Emergency, Ward A, ICU, Surgery).
*   **Custom Day Rows:** Define shifts by day name or date.
*   **Dynamic Tagging:** Create custom tags (e.g., "Night Shift", "Vacation", "On-Call") with personalized colors to instantly categorize rows.

### 2. Intelligent Staffing Rules
*   **One Position Per Day:** The app strictly enforces that an intern can only be assigned to **one position** per row. Moving an intern automatically clears their previous assignment for that day.
*   **Back-to-Back Alert System:** If an intern is assigned shifts on two consecutive days, the system triggers a **Visual Alert** (Red pulsing highlight) and adds a warning badge to the statistics table to prevent burnout.

### 3. Comprehensive Data Persistence
*   **Save Project:** Export your entire workspace (interns, tags, columns, and all current placements) into a single `.json` file.
*   **Load Project:** Import your saved JSON file at any time to continue exactly where you left off. No data is lost between sessions.

### 4. Professional Export Suite
*   **Excel:** Generate a clean `.xlsx` spreadsheet for administrative reporting.
*   **Word:** Export the table to a `.doc` format for official documentation.
*   **PNG Image:** Take a high-resolution screenshot of your schedule for easy sharing via messaging apps or email.

---

## 🚀 How to Use

1.  **Initialize Interns:** Use the sidebar to add the names of all medical interns.
2.  **Configure the Sheet:** Add your required hospital positions (Columns) and shift days (Rows).
3.  **Define Shift Types:** Create custom tags and colors to mark specific days as vacations or holidays.
4.  **Assign via Drag & Drop:** Simply drag an intern name from the sidebar into any dashed box on the grid.
5.  **Monitor Statistics:** Scroll down to see a real-time count of how many shifts each intern has per position and per tag.
6.  **Secure Your Work:** Click **"Save Project"** to keep a backup of your data as a JSON file.

---

## 🛠️ Technical Stack
*   **Frontend:** HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript.
*   **Data Export:** [SheetJS](https://sheetjs.com/) for Excel processing.
*   **Document Export:** Custom HTML-to-Word blob conversion.
*   **Image Processing:** [html2canvas](https://html2canvas.hertzen.com/) for high-quality screenshots.
*   **Storage:** JSON-based local file management.

---

## 👤 About the Developer
This application was envisioned and developed by **Alireza Zare** to bridge the gap between hospital administration needs and modern software simplicity. 

For feature requests, bug reports, or professional inquiries, please contact:
📧 **Email:** [3alirezare3@gmail.com](mailto:3alirezare3@gmail.com)

---
*Copyright © 2025 Alireza Zare. All rights reserved.*
