# DMS — Department Management System

A complete React + Vite rebuild of the uploaded Department Management System prototype. The original Flask/MySQL implementation has been replaced; this project contains no Python runtime, SQL database, Flask server, or custom backend server.

## Latest stability patch (v1.2.0)

- Fixed the shared add/edit dialog crash: `RecordEditor` now correctly imports React `useId`, which was previously referenced without an import and caused `useId is not defined` when opening pages that use the record editor.
- Added route-scoped error recovery so an unexpected page render error does not permanently trap the entire workspace.
- Refined Saturn: a larger globe, a tilted annular ring plane with independent ring-material rotation, and moving surface bands to suggest axial rotation. Its travel path stays within the main content area for more of the animation.
- Increased Saturn visibility in both themes and softened dashboard card opacity so the planet remains visible through the glass without sitting over text or controls.

## What's included

- **Four role workspaces:** Administrator, HOD, Faculty, and Student.
- **Authentication:** Firebase Authentication when configured, or a clearly-labelled demo sign-in when no Firebase credentials are present.
- **Database:** Cloud Firestore when configured; browser `localStorage` for demo mode. Demo mode is local to the current browser and is not cloud-synchronised.
- **Academic structure:** departments, engineering branches, B.Tech years 1–4, semesters 1–8, academic years, sections, and course catalogue.
- **Course operations:** course creation/editing, faculty-to-course/section allocations, and student enrollments.
- **Academic operations:** timetable management with faculty/section conflict checks, manual attendance marking/updating, attendance history, role-filtered notices, and CSV attendance export.
- **Dashboard and reports:** role-adapted statistics, attendance charts, branch summaries, and subject-wise attendance percentages.
- **UI:** responsive report-aligned editorial glass design: forest-green navigation, warm ivory surfaces, terracotta/copper accents, serif display headings, translucent layered panels, ambient orbital bubbles, micro-interactions, Lucide icons, and accessible contrast. Includes persistent light and dark themes.

## 1. Requirements

- Node.js 20 or later (Node 22 recommended)
- npm 10 or later
- A modern browser

No Python, Flask, MySQL, SQLAlchemy, or database server is needed.

## 2. Install and run in demo mode

1. Extract the ZIP and open the `dms_rebuilt` folder in VS Code.
2. Open the integrated terminal in that folder.
3. Install dependencies:

   ```bash
   npm install
   ```

   **Windows PowerShell note:** if `npm` is blocked by the PowerShell execution policy, use `npm.cmd install` and `npm.cmd run dev`. If `npm.cmd` is not found, use the installed Windows path: `& "C:\Program Files\nodejs\npm.cmd" install` and `& "C:\Program Files\nodejs\npm.cmd" run dev`.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (normally `http://localhost:5173`).

No Firebase configuration is required for the demo. Choose one of the sample role accounts on the sign-in page. Demo changes persist in the same browser using `localStorage` and are not shared across browsers or devices.

### Demo accounts

| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `Admin@123` |
| HOD | `hod` | `Hod@123` |
| Faculty | `faculty` | `Faculty@123` |
| Student | `student` | `Student@123` |

The login screen provides one-click role selection and fills in the same sample credentials. Use the sun/moon theme switcher on the sign-in page or top bar to alternate between light and dark themes; your choice is saved in the current browser.

## 3. Connect Firebase

### Create and configure the Firebase project

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Add a **Web App** and copy its Firebase config values.
3. In **Authentication → Sign-in method**, enable **Email/Password**.
4. Create a **Cloud Firestore** database.
5. Before first sign-in, create a `departments/dept-engineering` document in Firestore with fields such as `name: School of Engineering`, `code: SOE`, and `officeEmail: engineering@your-campus.edu`. The sample administrator profile uses this department ID.
6. Copy `.env.example` to `.env` in the project root, then fill in the Web App values:

   ```env
   VITE_FIREBASE_API_KEY=your-api-key
   VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your-project-id
   VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
   VITE_FIREBASE_APP_ID=your-app-id
   ```

7. Publish the included `firestore.rules` from the Firebase console (Firestore → Rules). Review and tighten them to match your institution's privacy policies before using real student data.
8. Restart Vite after changing `.env`:

   ```bash
   npm run dev
   ```

When Firebase config is detected, the login screen switches to Firebase email/password authentication and the top bar shows **FIREBASE MODE**. Firestore collections are synchronised in real time.

### Provision the first administrator

This project intentionally does not create privileged Firebase accounts from the browser. There is no trusted server in this stack to safely grant administrator roles.

1. In Firebase Authentication, create an account for the administrator.
2. Copy that account's UID.
3. In Firestore, create a `userProfiles` document whose document ID is exactly that UID.
4. Add these fields:

   ```json
   {
     "name": "Department Administrator",
     "email": "admin@your-campus.edu",
     "role": "admin",
     "departmentId": "dept-engineering"
   }
   ```

5. Sign in with that email and password. Create further user login accounts in Firebase Authentication and add a corresponding `userProfiles/{uid}` document with one of the roles `admin`, `hod`, `faculty`, or `student`.

The matching people directory records (`students`, `faculty`, or `hods`) are separate academic records. Create the person in People Directory and paste the authentication UID into its **Firebase Auth UID** field to link the directory record to the login account.

### Firestore collections

The client uses these collection names:

`userProfiles`, `departments`, `branches`, `programs`, `academicYears`, `semesters`, `sections`, `students`, `faculty`, `hods`, `courses`, `offerings`, `enrollments`, `timetable`, `attendance`, `notices`.

When Firestore is first connected, the database starts empty. The rich sample dataset is provided in demo mode; it is not automatically copied into a Firebase project.

## 4. Build for demonstration

Create the production bundle:

```bash
npm run build
```

Preview the production bundle locally:

```bash
npm run preview
```

The generated production files are written to `dist/`.

## 5. Important implementation notes

- **Demo persistence:** demo records are stored in the current browser's `localStorage`. Clearing browser site data removes them. This is not a cloud database or real account authentication.
- **Firebase user provisioning:** adding a person to the directory does not create a Firebase Authentication account. Create the login account in Firebase Authentication and link it with `userProfiles/{uid}` as described above.
- **No privileged client account creation:** creating users with elevated access from a browser would require a trusted server or Cloud Function. This project deliberately avoids adding one.
- **Firestore rules:** the included rules provide role-aware write restrictions and private role-profile access as a starter. They explicitly document the read-query hardening required before production. Do not store real student personal data until rules have been reviewed and narrowed to the institution's department, assigned classes, or individual student scope and tested using the Firebase Rules simulator.
- **Institution-specific policy:** the demo uses one sample School of Engineering. Department/branch structures, academic years, courses, sections, and assignments can be edited in the UI.
- **Attendance:** one attendance record is maintained per enrollment and class date. Re-submitting the same date updates that record rather than creating a duplicate.
- **Timetable:** creation checks overlapping times for both the selected faculty member and section.
- **Reports:** attendance percentage is calculated from submitted attendance records only. It is not inferred from timetable slots.

## 6. Suggested live demonstration

1. Sign in as Administrator. Show the directory, engineering branches, course catalogue, semesters, allocations, and enrollments.
2. Sign out and sign in as HOD. Show department course/section management, allocations, notices, and reports.
3. Sign in as Faculty. Mark a register for one of the assigned course offerings and revisit the attendance history.
4. Sign in as Student. Show the subject-wise attendance percentage, class timetable, and notices.
5. Export the attendance report CSV from the Administrator/HOD reports page.

## 7. Project structure

```text
src/
  components/       Shared glass UI, layouts, forms, tables, notifications
  context/          Authentication and data-store providers
  lib/              Firebase setup, demo seed data, helper functions
  pages/            Role dashboards and operational pages
  App.jsx           Role-aware routing
  main.jsx          React entry point
  styles.css        Responsive glassmorphism design system
firestore.rules    Firestore starter security rules
.env.example       Firebase environment template
```

## 8. Validation status

The refreshed source was checked for JavaScript/JSX syntax, local import path consistency, CSS parsing, and demo-data relationships (student-to-section, offering-to-course/section/branch/semester, enrollment references, and attendance uniqueness). A Vite production build and interactive browser test could not be completed in the authoring environment because dependencies are not installed here and the npm registry was unavailable. Run `npm install` followed by `npm run build` on your Windows computer before presenting or deploying the application.

## Visual identity (report + presentation aligned)

The interface takes its visual cues from the supplied Software Engineering Project report and presentation: forest-green structure, warm ivory content surfaces, muted sage, and restrained terracotta/copper accents. Serif display headings and clean editorial spacing echo the report cover and phase dividers without copying the document layout into the application. The presentation's orbital system illustration is translated into low-contrast floating glass bubbles and circular ambient details.

Both light and dark modes use the same green-and-copper identity. The theme switcher is available on the sign-in screen and in the authenticated top bar; the selection persists in this browser. The record forms use searchable, keyboard-operable glass dropdowns. Dependent choices now guide users through branch → section, section → matching branch courses, and student → course offerings for that student's section. Confirmation dialogs are rendered above page content instead of being clipped by cards or tables. Attendance course selection uses the same custom dropdown.

The redesigned interface follows the report's role-based scope and eight workflow modules: login and roles, students, faculty, academic structure, allocation/enrollment, timetable, attendance, and notices/reports. The requested implementation stack remains React + Vite + Firebase; the legacy stack shown in the proposal slides is not used by this application.

## Presentation stability and visual update

The current presentation-stability build keeps the report-aligned forest-green sidebar legible in both themes, removes the environment status pill from the top bar, and replaces the small decorative orb with a larger animated Saturn (slow page-wide drift, rotating rings and subtle surface movement). The Saturn is behind the interface, does not receive pointer events, and respects the operating system's reduced-motion preference.

Page navigation no longer waits behind the full-screen data-sync loader. Firestore records refresh in the background; a slow first sync is released after eight seconds with a non-blocking notice. Authentication and profile loading also have a timeout fallback. A page-render error now displays a recovery panel with a reload action instead of leaving an empty page.

After extracting the ZIP, open the inner `dms_rebuilt` folder (the folder containing `package.json`) in VS Code. If Firebase was configured in an earlier copy, copy that `.env` file into this folder; `.env` is not bundled. Then run:

```powershell
npm.cmd install
npm.cmd run dev
```

Run `npm.cmd run build` to check the production bundle before presenting. The source was statically parsed and import paths were checked for this update, but a Vite production build could not be completed in the authoring environment because dependency installation timed out.
