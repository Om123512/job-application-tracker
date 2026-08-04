# Job Application Tracker (React)

## Overview
A React + Vite application designed to help users track job applications through various status columns. It leverages React components, hooks, derived state, and local storage for data persistence.

## Features
*   **Application Tracking:** Track job applications across different status columns.
*   **State Management:** Utilizes React hooks for managing application state.
*   **Local Storage Persistence:** Saves application data to local storage for persistence across sessions.

## Tech Stack
*   React
*   JavaScript
*   HTML
*   CSS

## Setup
To set up the project locally:

1.  Clone the repository.
2.  Navigate to the project directory.
3.  Install dependencies using `npm install` (requires `package.json`).
4.  Start the development server with `npm run dev` (requires `vite.config.js`).

## Usage
Once the application is running, you can:

*   Add new job applications using the provided form (`src/components/ApplicationForm.jsx`).
*   Organize applications by dragging them between status columns (`src/components/StatusColumn.jsx`).
*   Your application data will be automatically saved to local storage.

## Project Structure
. (root)
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── components/
    │   ├── ApplicationForm.jsx
    │   └── StatusColumn.jsx
    └── styles.css

## Interview Questions
1.  How did you manage derived state in this application, and what are the benefits of using it for tracking application statuses?
2.  Can you explain the decision-making process behind using local storage for data persistence in this project, and what are its limitations?
3.  Describe how React hooks were utilized to manage component-specific logic and state within the `ApplicationForm` and `StatusColumn` components.
