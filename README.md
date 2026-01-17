# Urban Routes – Car Sharing QA Testing (Sprint 3)

🗓️ Project Details  
- Type: QA Bootcamp Project (TripleTen LatAm)  
- Execution Date: March 2025  
- Status: Completed and Approved
- Testing Type: Manual QA – Test Design & Execution

---

📌 Project Overview  
This project covers **manual quality assurance testing** for the **Car Sharing feature** in the Urban Routes application.  
The objective was to validate **UI design, functional behavior, and business logic** of the booking flow using structured QA artifacts such as **checklists, test cases, and defect reports**, following real-world QA practices.

Testing was executed based on **product requirements** and **Figma designs**, focusing on identifying **UI inconsistencies, logical errors, and missing or incorrect behaviors** during the reservation process.

---

🛠️ Tools & QA Techniques  
Tools Used:
- Google Sheets – Test case design, execution tracking, and checklists  
- Jira – Defect reporting and lifecycle management  
- Figma – UI and design validation  
- Google Chrome & Mozilla Firefox – Test execution

---

QA Techniques Applied:
- Checklist-based testing  
- Equivalence Class Partitioning (ECP)  
- Boundary Value Analysis (BVA)  
- Positive and Negative testing

---

🌍 Test Environment  
- Google Chrome – 800x600 (Design + Functional testing)  
- Mozilla Firefox – 1920x1080 (Design testing only)  

---

📋 Test Artifacts  
The following QA artifacts were created, executed, and documented:

• **Design Checklist – Booking Form (Camping Fare)**  
Visual validation of layout, typography, icons, map behavior, pop-ups, and selected fare appearance.  
🔗 Google Sheets: *https://docs.google.com/spreadsheets/d/1ITyKq0AixupUPhIFSiG3Ikigl0zZFy73/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true*

• **Checklist – “Payment Method” & “Add Card” Windows**  
Functional testing using equivalence classes and boundary values, including positive and negative scenarios.  
🔗 Google Sheets: *https://docs.google.com/spreadsheets/d/1ITyKq0AixupUPhIFSiG3Ikigl0zZFy73/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true*

• **Test Cases – “Reserve” Button Logic**  
Validation of button behavior across different user states (missing license, missing payment method, completed flow).  
🔗 Google Sheets: *https://docs.google.com/spreadsheets/d/1ITyKq0AixupUPhIFSiG3Ikigl0zZFy73/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true*

• **Test Cases – Car Reservation Functionality**  
End-to-end validation of the reservation flow, confirmation modals, cancellation logic, timers, and pricing display.  
🔗 Google Sheets: *https://docs.google.com/spreadsheets/d/1ITyKq0AixupUPhIFSiG3Ikigl0zZFy73/edit?usp=sharing&ouid=110773353333564353107&rtpof=true&sd=true*

---

🐞 Bug Reporting  
All failed test cases were logged in **Jira**, following industry-standard defect reporting practices.  
Each failed test includes a **linked Jira ticket ID** directly referenced in the test documentation.

Reported issues include:
- UI mismatches vs Figma designs  
- Incorrect reservation and cancellation behavior  
- Payment and driver license dependency issues  
- Map interaction and vehicle selection defects

---

📊 Test Metrics  
- Total Test Cases Executed: 90+  
- Passed: ~45%  
- Failed: ~55%  
- Bugs Reported: 30+  
- Critical Issues: Reservation flow, map interaction, confirmation modals  

---

📸 Visual Evidence  

### Kanban Board View (Jira)
<img width="1355" height="708" alt="jira-bug-reports-sp3" src="https://github.com/user-attachments/assets/1ab6fe00-3eb0-4dc1-ab36-2ed408d9dc57" />

### UI mismatches
<img width="1125" height="577" alt="Screenshot From 2026-01-16 18-56-46" src="https://github.com/user-attachments/assets/1ef60f59-6c90-4736-9743-10a60038be93" />
<img width="468" height="402" alt="Screenshot From 2026-01-16 18-54-23" src="https://github.com/user-attachments/assets/cb069270-a69a-41a4-b779-8ffb7270ff0a" />

### Reservation confirmation defects
https://www.loom.com/share/bebff2703b854937b83b52dfd5530d17?sid=33c73757-b26e-4435-bdf9-6f92c486bd45

### Map behavior inconsistencies
<img width="1703" height="787" alt="Screenshot From 2026-01-16 19-00-10" src="https://github.com/user-attachments/assets/7b37f923-41a7-43fd-bde3-cc556b150815" />

## 🎯 Key Takeaways
- Strong defect detection in critical user flows
- Clear alignment between requirements, design, and testing
- Real-world Jira-based bug reporting experience
- Comprehensive manual QA coverage from design to execution

## 🌐 Language Note (Important)

> ⚠️ **Documentation Language Notice**  
All test cases and bug reports for this project were originally created and delivered in **Spanish**, as required by the project guidelines at the time of execution.

To preserve authenticity and avoid misinterpretation, the original documents have been kept in Spanish.  
This README provides a **clear English summary** of the scope, execution, and results for international reviewers.
