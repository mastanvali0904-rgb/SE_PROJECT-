# Nexus DMS --- Department Management System (V5)

A role-based Department Management System built with **React, Vite and
Firebase**. Version 5 introduces a celestial day/night visual
experience: a rotating Saturn scene, a sunrise/sunset transition, and a
persistent sun or moon state that follows the selected theme.

> **Project status:** Academic demonstration project. Run the production
> build and test the workflows in your own environment before presenting
> or deploying it for real institutional use.

## Table of contents

-   [Features](#features)
-   [Technology stack](#technology-stack)
-   [User roles](#user-roles)
-   [V5 visual experience](#v5-visual-experience)
-   [Requirements](#requirements)
-   [Getting started](#getting-started)
-   [Demo mode](#demo-mode)
-   [Firebase setup](#firebase-setup)
-   [Build and preview](#build-and-preview)
-   [Project structure](#project-structure)
-   [Firestore data collections](#firestore-data-collections)
-   [Security and deployment notes](#security-and-deployment-notes)
-   [Troubleshooting](#troubleshooting)

## Features

### Academic administration

-   Manage departments, engineering branches, programs, academic years,
    semesters and sections.
-   Manage student, faculty and HOD directory records.
-   Create and update courses, including course codes and academic
    placement.
-   Allocate faculty to course offerings and sections.
-   Manage student enrollments.

### Academic workflows

-   Maintain class timetables with faculty and section time-conflict
    checks.
-   Mark and update attendance for course offerings.
-   Review attendance history and attendance percentages.
-   Publish and view role-relevant notices.
-   View dashboard summaries, charts and reports.
-   Export attendance report data as CSV where available in the reports
    interface.

### Role-based workspaces

The interface provides separate navigation and views for: -
Administrator - Head of Department (HOD) - Faculty - Student

Access to protected screens and operations is controlled in the
application according to the signed-in user's role. Firebase deployments
must also enforce access through Firestore Security Rules; frontend
checks alone are not a security boundary.

## Technology stack

  Area                           Technology
  ------------------------------ -------------------------------------------------
  Frontend                       React 18
  Build and development server   Vite 6
  Routing                        React Router
  Authentication                 Firebase Authentication
  Database                       Cloud Firestore
  Icons                          Lucide React
  Charts                         Recharts
  Styling                        Custom responsive CSS and glassmorphism effects

This implementation does **not** require Python, Flask, MySQL,
SQLAlchemy, a manually managed SQL database, or a custom backend server.

## User roles

  -----------------------------------------------------------------------
  Role                                Main capabilities
  ----------------------------------- -----------------------------------
  Administrator                       Institution-wide people and
                                      academic structure management,
                                      courses, allocations, enrollments,
                                      notices and reports

  HOD                                 Department-level academic
                                      management, course and section
                                      oversight, faculty allocations,
                                      notices and department reports

  Faculty                             Assigned courses and classes,
                                      attendance entry and history,
                                      relevant notices and course
                                      information

  Student                             Personal academic information,
                                      enrolled courses, timetable,
                                      attendance and notices
  -----------------------------------------------------------------------

The exact records and actions visible to each role depend on the role
profile and configured data.

## V5 visual experience

V5 retains the project's report-aligned visual identity: - Forest-green
structure and navigation. - Warm ivory surfaces in light mode. - Deep
green surfaces in dark mode. - Restrained terracotta and copper
accents. - Editorial serif display headings with readable interface
typography. - Layered translucent glass panels and soft ambient
lighting.

### Celestial theme behaviour

-   **Light mode:** a warm sun rises into view and remains visible while
    light mode is active. Saturn continues its slow scenic movement and
    independent surface/ring animation.
-   **Dark mode:** the sun lowers and a cratered moon rises and remains
    visible. Saturn follows an elliptical path around the moon while its
    surface bands and ring material continue moving.
-   The selected theme is saved in the browser using the
    `nexus-dms-theme` local-storage preference.
-   Decorative celestial elements do not intercept clicks and respect
    the operating system's reduced-motion preference.

## Requirements

Install the following before running the project:

-   **Node.js 20 or later** (Node.js 22 recommended).
-   **npm 10 or later** (included with the Node.js installer).
-   A modern browser such as Chrome, Edge or Firefox.

Check your installed versions:

``` bash
node -v
npm -v
```

## Getting started

1.  Download or clone this repository.

2.  Extract the ZIP if you downloaded the project as an archive.

3.  Open the project folder containing `package.json` in VS Code or a
    terminal.

4.  Install dependencies:

    ``` bash
    npm install
    ```

5.  Start the Vite development server:

    ``` bash
    npm run dev
    ```

6.  Open the local URL printed in the terminal. Vite normally uses:

    ``` text
    http://localhost:5173
    ```

### Windows PowerShell users

If PowerShell reports that `npm.ps1` cannot be loaded because script
execution is disabled, you do not need to reinstall Node.js or change
the machine-wide execution policy. Use the Windows command wrapper:

``` powershell
npm.cmd install
npm.cmd run dev
```

To create a production build:

``` powershell
npm.cmd run build
```

Alternatively, open **Command Prompt (cmd)** as the VS Code terminal
profile and use the regular `npm` commands.

> Run commands from the folder that contains `package.json`, not from
> the parent folder. If the terminal cannot find `package.json`, change
> into the inner project directory first.

## Demo mode

The project can run without Firebase credentials. When the Firebase
environment variables are left empty, the application uses its clearly
labelled local demo mode.

-   Use the sample role sign-in options shown on the login screen.
-   Demo records are stored in the current browser's `localStorage`.
-   Demo data is not synchronised to Firebase, another browser, or
    another device.
-   Clearing the browser's site data can remove locally stored demo
    changes.
-   Demo mode is for evaluation and demonstration; it is not real
    account authentication or a shared institutional database.

The sample sign-in options and credentials are provided by the
application's login screen. Use those displayed values rather than
assuming demo credentials will remain unchanged between revisions.

## Firebase setup

Firebase is optional for local demo mode. To use Firebase Authentication
and Cloud Firestore:

### 1. Create a Firebase project

1.  Open the [Firebase Console](https://console.firebase.google.com/).
2.  Create a Firebase project.
3.  Add a Web App to the project.
4.  Copy the Firebase web configuration values.

### 2. Enable authentication

1.  In Firebase Console, open **Authentication → Sign-in method**.
2.  Enable **Email/Password** sign-in.
3.  Create the required user accounts through Firebase Authentication.

### 3. Create Firestore

1.  Open **Firestore Database** in the Firebase Console.
2.  Create a database.
3.  Review the project's `firestore.rules` file.
4.  Publish appropriately reviewed rules from **Firestore → Rules**.

Do not use real student or staff information until the rules have been
reviewed, tested and restricted to the institution's actual access
policy.

### 4. Configure environment variables

Copy `.env.example` to a new file named `.env` in the project root. Fill
in the Firebase Web App values:

``` env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

Keep `.env` local and do not commit it. The repository should contain
`.env.example` with blank values, not your private environment file.

Restart the development server after editing `.env`:

``` bash
npm run dev
```

### 5. Create the initial department and administrator profile

The application expects the sample engineering department document to
exist when using the sample administrator profile. Create a document in
the `departments` collection with document ID:

``` text
dept-engineering
```

Example fields:

``` json
{
  "name": "School of Engineering",
  "code": "SOE",
  "officeEmail": "engineering@your-campus.edu"
}
```

Create the administrator's account in Firebase Authentication. Copy its
Firebase Auth UID, then create a document in `userProfiles` whose
document ID is exactly that UID.

Example profile:

``` json
{
  "name": "Department Administrator",
  "email": "admin@your-campus.edu",
  "role": "admin",
  "departmentId": "dept-engineering"
}
```

Supported role values are:

-   `admin`
-   `hod`
-   `faculty`
-   `student`

Create corresponding Firebase Authentication accounts and
`userProfiles/{uid}` documents for other users. The people-directory
records (`students`, `faculty` and `hods`) are separate from
authentication profiles; link the relevant directory record to the
account using its Firebase Auth UID field.

> The browser application intentionally does not grant privileged roles
> during public sign-up. Privileged account provisioning must be
> performed through a trusted administrative process.

## Build and preview

Create the optimised production bundle:

``` bash
npm run build
```

Preview the production bundle locally:

``` bash
npm run preview
```

Vite writes the production output to:

``` text
dist/
```

The `dist` directory is the static site output to publish using a
suitable static hosting provider. Configure the host to serve
`index.html` for application routes if required by the hosting platform.

## Project structure

``` text
dms_rebuilt/
├── src/
│   ├── components/       # Shared UI, layout, forms and record editor
│   ├── context/          # Authentication and data-store contexts
│   ├── lib/              # Firebase setup, demo data and utilities
│   ├── pages/            # Dashboard and role workflow pages
│   ├── App.jsx           # Application routes and role-aware layout
│   ├── main.jsx          # React entry point
│   └── styles.css        # Responsive styling and celestial glass UI
├── .env.example          # Firebase environment variable template
├── firestore.rules       # Firestore starter security rules
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Firestore data collections

The application uses the following collection names:

``` text
userProfiles
departments
branches
programs
academicYears
semesters
sections
students
faculty
hods
courses
offerings
enrollments
timetable
attendance
notices
```

A newly connected Firestore database starts empty. Demo sample data is
not automatically copied into Firebase. Add the required academic
structure and user records to the Firebase database before using
Firebase mode.

## Security and deployment notes

-   Firebase web configuration values are used by the browser and are
    not a substitute for access control.
-   Enforce data permissions with Firestore Security Rules and test them
    using the Firebase Rules simulator.
-   The included `firestore.rules` file is a starting point. Review and
    harden its query and document access restrictions for your
    institution before production use.
-   Do not put service-account private keys, admin SDK credentials,
    passwords, or other privileged secrets in frontend code or committed
    environment files.
-   Do not store real student personal information until authentication,
    role mapping, Firestore rules, and data access boundaries have been
    reviewed.
-   Test the production build, role permissions, attendance workflows,
    and data recovery process before a public demonstration or
    deployment.
-   Demo mode is browser-local and must not be represented as a
    production cloud deployment.

## Troubleshooting

### `npm` is not recognised

Install Node.js from the [official Node.js
website](https://nodejs.org/), then close and reopen VS Code or the
terminal. Confirm with:

``` bash
node -v
npm -v
```

### PowerShell says `npm.ps1` cannot be loaded

Use:

``` powershell
npm.cmd install
npm.cmd run dev
```

Or switch the VS Code terminal profile to Command Prompt.

### `ENOENT: no such file or directory, open 'package.json'`

The terminal is in the wrong directory. Open the inner project folder
containing `package.json`, then run the commands again.

### Firebase mode is not enabled

Check that all required `VITE_FIREBASE_*` values are present in `.env`.
Ensure the file is in the same folder as `package.json`, then restart
Vite.

### A Firestore operation is denied

Check that: - The user is signed in with the expected Firebase
account. - A matching `userProfiles/{uid}` document exists. - Its role
and department fields are correct. - Firestore rules allow the requested
operation for that role. - The required documents and referenced IDs
exist.

### The production build fails

Run the following from the project root and review the first reported
error:

``` bash
npm install
npm run build
```

Resolve missing dependencies, invalid imports, or configuration issues
before deployment.

## Suggested demonstration flow

1.  Sign in as Administrator and demonstrate people directory and
    academic structure management.
2.  Demonstrate course catalogue changes and faculty-course allocations.
3.  Sign in as HOD and show department-level course, section, notice and
    report workflows.
4.  Sign in as Faculty and demonstrate attendance marking and attendance
    history.
5.  Sign in as Student and show enrolled courses, timetable, attendance
    and notices.
6.  Switch between light and dark modes to demonstrate the sun, moon and
    Saturn scene.
7.  If using Firebase mode, verify that the changes are reflected in
    Firestore. If using demo mode, explain that data is local to the
    browser.

## Acknowledgements

Developed as an academic Department Management System project. The
interface translates the project's academic report and presentation
identity into a responsive web application with a celestial
glass-inspired visual theme.

------------------------------------------------------------------------

**Version:** V5 --- Celestial Sun, Moon & Saturn Theme\
**Frontend:** React + Vite\
**Cloud services:** Firebase Authentication and Cloud Firestore
(optional; demo mode is available)
