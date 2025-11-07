# Nail Salon Business Website

A client-facing website developed for a local nail salon, functioning as a small business management application. The site features two primary modules: an interactive appointment booking system and a multi-course registration system.

It also includes a client-side administrator panel to view and manage all submissions.

## 🚀 Key Features

### 1. Appointment Booking Module
* An interactive form for clients to book nail treatments.
* Includes fields for personal details, treatment type, and preferred day/time slots.
* Features a modern **drag-and-drop file uploader** for clients to share inspiration photos.
* Validates user input using client-side JavaScript.

### 2. Course Registration Module
* A separate, dedicated form for users to register for professional courses.
* Allows selection from multiple different courses, each with its own set of dates and times.
* Includes validation and logic specific to course registration.

### 3. Administrator Panel
* A password-protected admin page (`manager.html`) for the business owner.
* Fetches and displays all submissions from *both* the appointment and course forms.
* Allows the administrator to "remove" entries, demonstrating data management.

## 📊 Data Handling
The application uses the browser's **`localStorage`** as a client-side database. Custom JavaScript logic (`readAndWriteData.js`) was implemented to:
* Serialize and save form data as strings.
* Use different key-naming conventions to distinguish between appointment data and course data.
* Fetch, parse, and display this data dynamically on the administrator panel.

## 💻 My Contribution
As part of the front-end team, I focused on the development of the **Appointment Booking Module**.
My specific responsibilities included:
* Implementing the HTML structure and CSS styling for the appointment form.
* Developing the client-side JavaScript logic for the interactive elements, including input validation.
* Integrating the drag-and-drop file upload feature for client inspiration photos.
* Ensuring the appointment data was correctly captured and prepared for saving to localStorage.

## 🛠️ Technologies Used
* HTML5
* CSS3
* JavaScript (ES6+)
* Visual Studio Code

## 🤝 Team
This project was a collaborative effort, developed as part of our 3rd-semester coursework by a team of four students.
My specific contribution is detailed in the "My Contribution" section above.
