# MY Doctor — Hospital Management System

A simple browser-based appointment booking frontend built with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract the ZIP.
2. Open the `MY-Doctor` folder in VS Code.
3. Double-click `index.html` to open it in a browser, or use VS Code Live Server.

No login, signup, XAMPP, PHP, MySQL, Node.js or database setup is required.

## Features
- Home page with the supplied medical hero image
- Find a Doctor with live search
- Book Appointment form
- Booking-success popup after a successful booking
- Booked Appointments list
- Cancel an appointment
- Duplicate doctor/date/time slot check within this browser
- Hospital Dashboard with local booking overview
- Responsive layout for desktop and mobile

## Data and hosting note
Bookings are stored in the browser's LocalStorage on the device/browser where they are made. They remain after refresh on that browser, but they do not sync to another device or browser. This is a frontend demonstration, not a shared live hospital system. Do not enter real patient or medical information.

## Deploy to Vercel
1. Upload the contents of this folder to a GitHub repository.
2. Import that repository into Vercel.
3. Select Framework Preset: **Other**.
4. Leave Build Command blank and set Output Directory to `.` if needed.
5. Deploy.
