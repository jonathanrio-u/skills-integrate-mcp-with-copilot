# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities as an authenticated teacher
- View participant lists without signing in

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure teacher credentials in the environment. Do not commit credentials:

   ```
   export TEACHER_USERNAME=teacher
   export TEACHER_PASSWORD='replace-with-a-strong-password'
   ```

3. Run the application:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                              |
| ------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| GET    | `/activities`                                                     | Get all activities and participant lists                                 |
| GET    | `/auth/me`                                                        | Validate teacher credentials                                             |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up a student (teacher credentials required)                         |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher credentials required)                   |

Teacher credentials are configured with `TEACHER_USERNAME` and `TEACHER_PASSWORD`;
if either is missing, teacher operations are disabled. The browser keeps the
credentials only in memory until logout or page reload. Use HTTPS when deploying
outside local development because HTTP Basic authentication must be protected
in transit.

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
