# Xrevia LMS

Xrevia LMS is a university-style learning management system built with a Vue 3 + Vite frontend and custom Odoo addons.

**[Open the public demo](https://faresfadly1.github.io/Xrevia-LMS/)** (sample data, no sign-in; use the shield icon to change the role)

![Student dashboard of the public demo with courses, tasks and announcements](docs/screenshots/student.png)

| Teacher | Admin |
| --- | --- |
| ![Teacher dashboard of the public demo](docs/screenshots/teacher.png) | ![Admin dashboard of the public demo](docs/screenshots/admin.png) |

## Features

- **Student:** courses and lessons, lesson progress, assignments, quizzes, grades, calendar, announcements, profile
- **Teacher:** own courses and students, assignments and grading, attendance sessions, quizzes, gradebook
- **Admin:** users, courses, departments, reports and settings; student accounts can be imported from CSV in Odoo

Some demo pages show sample data only. The actions that are saved in Odoo are listed under [How Vue and Odoo work together](#how-vue-and-odoo-work-together).

## Structure

- `src/`: Vue frontend source for the LMS website experience
- `public/`: static frontend assets
- `odoo-addons/my_custom_lms/`: base LMS Odoo module
- `odoo-addons/my_custom_lms_live/`: live university LMS extensions and controllers
- `odoo-addons/xrevia_lms_vue/`: Odoo website wrapper and deployed frontend integration

## How Vue and Odoo work together

```mermaid
flowchart LR
    V[Vue 3 app<br/>Pinia store] -->|/lms/api| C[Odoo controllers<br/>my_custom_lms_live]
    W[xrevia_lms_vue<br/>serves the built app at /xrevia-lms] --> V
    C --> M[lms.* models] --> D[(PostgreSQL)]
    V -.->|GitHub Pages| X[Demo data<br/>src/demoData.js]
```

| Addon | Role | Depends on |
| --- | --- | --- |
| `my_custom_lms` | Courses, lessons, enrollments, quizzes and announcements; roles and record rules | `website`, `portal`, `mail`, `website_slides` |
| `my_custom_lms_live` | Assignments, attendance, lesson progress, analytics, sign-in page and the API for the Vue app | `my_custom_lms`, `portal`, `website`, `base_setup` |
| `xrevia_lms_vue` | Page that loads the built Vue app | `website` |

The Vue app first asks `/lms/api/live_bootstrap` for the data of the signed-in user. Without a session, Odoo answers `401`. These actions are saved in Odoo and need a signed-in user:

| Endpoint (`POST /lms/api/…`) | Action |
| --- | --- |
| `track_lesson` | Lesson progress |
| `update_profile`, `update_avatar`, `change_password` | Own account |
| `submit_quiz`, `submit_assignment` | Student work |
| `doctor/save_assignment`, `doctor/grade_assignment` | Teacher: assignments |
| `doctor/create_attendance_session`, `doctor/save_attendance`, `doctor/reopen_attendance` | Teacher: attendance |

## Frontend

Requires Node.js 22 or newer.

```bash
npm ci
npm run dev
npm run build
npm run build:pages
```

## GitHub Pages Demo

The public GitHub Pages site runs in a self-contained demo mode with seeded university data and role switching for:

- Student
- Teacher
- Admin

The root `index.html` automatically loads the built demo assets on GitHub Pages and the Vite source entry during local development.

To refresh the public demo assets after frontend changes:

```bash
npm run build:pages
```

That command rebuilds the app and syncs the generated static files into the repo root `assets/` folder for GitHub Pages.

## Odoo Addons

Copy the addons inside `odoo-addons/` into your Odoo custom addons path or point `addons_path` to them. You need Odoo 18.0 Community and PostgreSQL. Install all three in a **new** database:

```bash
odoo -c /etc/odoo/odoo.conf -d lms_new -i my_custom_lms,my_custom_lms_live,xrevia_lms_vue --stop-after-init
```

Restart Odoo and open `http://<server>:8069/xrevia-lms`. The addons change the home page and the Odoo sign-in page, so don't install them in a database that already has another website.

After changing the frontend, run `npm run build` and copy the files from `dist/` to `odoo-addons/xrevia_lms_vue/static/xrevia/`. Raise the `?v=` value in `views/lms_index.xml` so that browsers load the new files, then upgrade `xrevia_lms_vue`.

## Testing

There are no automated tests yet. Checked on 27 and 28 December 2026:

| Check | Result |
| --- | --- |
| `npm ci` and `npm run build` | Passed (after refreshing `package-lock.json`, which was out of date) |
| Installation of the three addons in an empty Odoo 18.0 database | Passed, no errors |
| `/xrevia-lms` | Opens |
| `/` without a session | Goes to the Xrevia sign-in page |
| `/lms/api/live_bootstrap` without a session | `401`, no data |
| Public demo: student, teacher and admin views | Open |

Not tested: the Vue app with a signed-in Odoo user, file uploads, and an upgrade of an existing database.

## Notes

- The live frontend assets are served through Odoo.
- The GitHub Pages version is a static demo and does not require the Odoo backend.
- The names in the demo are sample data.
- `xrevia_lms_vue` has no license entry in its manifest, so Odoo treats it as LGPL-3 and shows a warning. The other two addons declare LGPL-3. The Vue frontend has no license yet.
- The repository keeps the frontend source and the Odoo implementation together so the full LMS can be versioned in one place.
