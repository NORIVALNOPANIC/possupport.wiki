# Overview

The Support Form Project is designed to efficiently collect and manage customer support requests using a web form that integrates with Google Sheets. The project aims for a clean, Apple-style user interface that is responsive and user-friendly on both desktop and mobile devices, including tablets like iPads.

Project Structure

The project is organized into multiple files and directories to ensure code readability and maintainability:


index.html: HTML structure of the support form, including sections for support information, form inputs, and the submission summary.

css/styles.css: Styles for the page, focusing on a clean, minimalistic aesthetic with organized spacing and rounded borders.

js/script.js: JavaScript logic for form submission, dynamic layout adjustments based on device orientation, and Google Apps Script integration.

assets/: Static resources like images used in the webpage.

# Features

Responsive Design

Automatically adjusts the form layout based on screen size and orientation (portrait vs. landscape).

Two-column layout for information fields in landscape mode to optimize horizontal space usage.

Styles adapt specifically for tablets like iPads to avoid content being cut off.

# Form Submission Integration

Captures business information and customer details, sending the data to a Google Sheet using Google Apps Script.

Upon successful submission, the user is redirected to a confirmation page or shown a confirmation pop-up.

Displays an error pop-up if submission fails, providing further guidance.

# Google Apps Script Integration

Uses a Google Apps Script Web App URL to post captured data into a designated Google Sheet.

Handles form submission with fetch requests to the Google Apps Script endpoint.

# Key Components

HTML (index.html)

Contains the main structure, including a container for the logo, header, support information, form inputs, and submission summary.

Uses Bootstrap for layout and responsive design to ensure the page adjusts gracefully across different devices.

CSS (styles.css)

Provides a simple, elegant appearance with rounded corners, box shadows, and consistent padding.

Uses media queries to adapt the container and form fields for landscape orientation, especially on iPads.

Custom styles for form elements (buttons, input fields, checkboxes) to create a modern, minimalistic look.

JavaScript (script.js)

Manages form submission using the fetch API to send data to the Google Apps Script URL.

Includes event listeners for resize and orientationchange to dynamically adjust the layout based on device orientation.

Generates dynamic data such as ticket numbers and request times to provide unique identifiers for each submission.

# Deployment

The project is hosted using GitHub Pages for easy access and testing.

Enable GitHub Pages in the repository settings, selecting the main branch.

The deployed page is accessible via a public URL provided by GitHub Pages, making it easy for the development team to test changes in real-time.

# Usage

Form Submission: Fill in the fields and submit the form. The data is stored in a Google Sheet, acting as the backend for support requests.

Testing: Developers should test responsiveness on desktop and tablet devices, focusing on the form layout for iPads in landscape mode.

Error Handling: If there is a connectivity issue with Google Apps Script, an alert is shown to the user with a contact number for assistance.

# To Do for Developers

Enhance Responsiveness: Refine styles for other devices (e.g., smartphones, larger screens).

Improve Accessibility: Add appropriate labels and ARIA attributes to form fields for better accessibility.

Testing and Debugging: Continue testing Google Sheets integration and handle edge cases where Google Apps Script may fail.

Page Optimization: Minimize CSS and JavaScript for faster loading, particularly on mobile networks.

Feel free to clone the repository and experiment with new features or improve existing components to further enhance the user experience.