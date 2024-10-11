Wiki: Support Form Project

Overview

The Support Form Project is designed to collect and manage customer support requests efficiently using a web form that integrates with Google Sheets. The project aims for a clean, Apple-style user interface that is responsive and user-friendly on both desktop and mobile devices, including tablets like iPads.

Project Structure

The project is organized into multiple files and directories to ensure code readability and maintainability:

possupport/
├── index.html        # Main HTML file containing the structure of the page
├── css/
│   └── styles.css    # Contains all the styles for the webpage
├── js/
│   └── script.js     # JavaScript for handling form submission and responsiveness
└── assets/
    └── logo.png      # Image assets used on the webpage

index.html: Contains the HTML structure of the support form, split into sections for information, form inputs, and the submission summary.

css/styles.css: Handles the styling of the page, following a clean and minimal aesthetic, with rounded borders and organized spacing for better readability.

js/script.js: Manages the logic for form submission, dynamic layout adjustments based on device orientation, and Google Apps Script integration.

assets/: Holds images or other static resources needed for the webpage.

Features

Responsive Design

The form layout adjusts automatically based on screen size and orientation (portrait vs. landscape).

Two-column layout is used for information fields when in landscape mode to make better use of horizontal space.

Styles adapt specifically for tablets like iPads to avoid cutting off content.

Form Submission Integration

The form captures business information and customer details, and sends the data to a Google Sheet using Google Apps Script.

Upon successful submission, the user is redirected to a confirmation page or shown a confirmation pop-up.

In case of errors, a pop-up is displayed to the user, providing guidance on further actions.

Google Apps Script Integration

The form submission uses a Google Apps Script Web App URL to post the captured data into a designated Google Sheet.

The script.js file contains logic for making a fetch request to the Google Apps Script endpoint.

Key Components

HTML (index.html)

The main structure includes a container for the logo, header, support information, form inputs, and a submission summary.

Bootstrap is used for layout and responsive design classes, ensuring the page adjusts gracefully across different devices.

CSS (styles.css)

Styles focus on providing a simple yet elegant appearance with rounded corners, box shadows, and consistent padding.

Media queries are used to adapt the container and form fields in landscape orientation, especially for iPad screens.

Custom styles for form elements like buttons, input fields, and checkboxes provide a more modern, minimalistic look.

JavaScript (script.js)

Handles the form submission process using the fetch API to send data to the Google Apps Script URL.

Includes event listeners for resize and orientationchange to adjust the layout dynamically based on the device's current orientation.

Generates dynamic data like ticket numbers and request times to provide unique identifiers for each form submission.

Deployment

The project is hosted using GitHub Pages for easy access and testing.

To deploy, simply enable GitHub Pages in the repository settings, selecting the main branch.

The deployed page is accessible via a public URL provided by GitHub Pages, making it easy for the development team to test changes in real-time.

Usage

Form Submission: Fill in the fields and submit the form. The data is sent to a Google Sheet, which acts as the backend storage for support requests.

Testing: Developers should test responsiveness on both desktop and tablet devices. Special attention should be given to the form layout on iPads in landscape mode.

Error Handling: If there is a connectivity issue with Google Apps Script, an alert will be shown to the user with a contact number for further assistance.

To Do for Developers

Enhance Responsiveness: Further refine styles for other devices (e.g., smartphones, larger screens).

Improve Accessibility: Ensure all form fields have appropriate labels and ARIA attributes for better accessibility.

Testing and Debugging: Continue testing the integration with Google Sheets, and handle edge cases where the Google Apps Script might fail.

Page Optimization: Minimize CSS and JavaScript for faster loading, especially on mobile networks.

Feel free to clone the repository and start experimenting with new features, or improve existing components to enhance the user experience further.

 