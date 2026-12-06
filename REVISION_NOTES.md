# DMS visual and interaction refresh

This revision uses the supplied Software Engineering Project report and slide deck as the visual reference.

## Visual direction

- Forest-green navigation and structural elements, reflecting the report cover and phase banners.
- Warm ivory content surfaces, muted sage support tones, and restrained terracotta/copper highlights.
- Serif display headings with clear, editorial spacing.
- Frosted glass panels, soft orbital rings, ambient bubbles, and glossy option bubbles, kept restrained for readability.
- Persistent light and dark themes that share the same green/copper identity.
- Larger labels, controls, table text, and section summaries for presentation visibility.

## Interaction fixes

- Searchable custom dropdowns for record forms and faculty attendance course selection.
- Keyboard support for Enter, Escape, and arrow-key selection.
- Dropdown menus render above dialogs and page cards, with outside-click closing.
- Branch selection filters student sections.
- Section selection filters courses and faculty to the same branch; courses also match the section semester.
- Student selection filters enrollments to the student's section.
- B.Tech year selection restricts section semester options to the correct pair.
- Confirmation dialogs use a portal layer and focus handling rather than browser-native confirmation popups.
- Form validation errors stay visible in the dialog without causing an unhandled submission rejection.
- Record deletion guards protect linked student/section/academic-year records.

## Project stack and data

React + Vite, Firebase Authentication, Cloud Firestore, Lucide icons, and browser-local demo persistence when Firebase is not configured. No legacy backend or SQL database has been reintroduced.

Demo accounts and the Firebase setup are documented in `README.md`. Copy a previously configured `.env` into this extracted project folder if using Firebase; `.env` is intentionally not included in the ZIP.
