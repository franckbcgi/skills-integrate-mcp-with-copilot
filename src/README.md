# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher login to sign up or unregister students
- Public viewing of activities and registered participants

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Set `TEACHER_USERNAME`, `TEACHER_PASSWORD`, and `SESSION_SECRET` in the
   environment before starting the application. `SESSION_SECRET` must contain
   at least 32 characters. Keep these values out of source control; use a
   unique, randomly generated secret and a strong teacher password.

3. Run the application:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                         |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities with their details and current participant count |
| GET    | `/auth/session`                                                   | Check whether the current browser is logged in as a teacher          |
| POST   | `/auth/login`                                                     | Log in with configured teacher credentials                          |
| POST   | `/auth/logout`                                                    | Log out the current browser                                         |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up a student (teacher login required)                          |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher login required)                    |

Teacher sessions are stored in an HTTP-only, same-site cookie and expire after
eight hours. Use HTTPS when deploying outside a local development environment.

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
