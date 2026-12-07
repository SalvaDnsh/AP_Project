# Course Selection System

**A Django application for browsing course offerings, selecting classes, and viewing a weekly schedule.**

[Project at a glance](#project-at-a-glance) · [Screenshots](#screenshots) · [Run locally](#run-locally) · [Repository guide](#repository-guide)

An Advanced Programming group project that combines a SQLite-backed Django application with a server-rendered HTML interface.

## Project at a glance

| Component | Description |
| --- | --- |
| Student workflows | Registration, sign-in, course search and filtering, course selection, and a weekly schedule |
| Selection rules | Course capacity, a 20-credit limit, and checks for courses with the same day and time slot |
| Staff workflows | Manage courses and user accounts through the staff dashboard |
| Backend | Django models, forms, views, URL routes, and SQLite migrations |
| Frontend | Django HTML templates and JavaScript for course selection |

## Screenshots

These screenshots were captured in Chromium while running the Django app with fictional course and account data.

### Home page

![Original home page with a campus photo and the course-selection introduction](assets/screenshots/home.png)

### Course catalog

![Course catalog showing five courses and nine selected credits](assets/screenshots/course-catalog.png)

### Weekly schedule

![Weekly schedule showing three selected courses in their time slots](assets/screenshots/weekly-schedule.png)

### Staff dashboard

![Staff dashboard with links to add and manage courses and users](assets/screenshots/staff-dashboard.png)

### Sign-in

![Sign-in page with student ID and password fields](assets/screenshots/sign-in.png)

## Run locally

Use Python 3.10 or later. These commands start the course project as a local demo.

```bash
git clone https://github.com/SalvaDnsh/AP_Project.git
cd AP_Project
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [the local home page](http://127.0.0.1:8000/). Use the superuser to add a department at `/admin/` and a course from the staff dashboard. Register a separate student account to try selecting courses and viewing the weekly schedule. Start with a class time such as `8:00-10:00` to match a schedule slot.

## Repository guide

| Location | Contents |
| --- | --- |
| [`course_selection_project/`](course_selection_project) | Django settings, root URL routes, and application entry points |
| [`courses/`](courses) | Course and user models, migrations, forms, and views |
| [`courses/templates/courses/`](courses/templates/courses) | Student and staff pages |
| [`templates/`](templates) | Shared page layout and home page |
| [`static/`](static) | Original stylesheet and images from the course submission |
| [`assets/screenshots/`](assets/screenshots) | Browser captures of the running application |

## Academic context

The original backend was uploaded to this repository. An earlier frontend snapshot was uploaded to [education](https://github.com/SalvaDnsh/education). The consolidated history preserves both sets of commits. The app URL configuration was recovered from an earlier commit. The course submission archive supplied the original shared layout, home page, styled templates, stylesheet, and images.
