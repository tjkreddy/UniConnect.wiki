# API Endpoints Overview

This page provides a high-level overview of the main API endpoints available in the Uniconnect backend. These endpoints are consumed by the React frontend to power the application's features.

**Base URL:** `/api`

## Authentication (`/auth`)

*   `POST /auth/register`: Register a new user.
*   `POST /auth/login`: Log in an existing user and receive a JWT.
*   `GET /auth/me`: Get the profile of the currently authenticated user.
*   `POST /auth/logout`: Log out the user (typically involves client-side token removal).

## Announcements (`/announcements`)

*   `GET /announcements`: Get all announcements (with potential filtering/pagination).
*   `POST /announcements`: Create a new announcement (Admin/Faculty roles).
*   `GET /announcements/:id`: Get a specific announcement.
*   `PUT /announcements/:id`: Update an announcement (Admin/Faculty roles).
*   `DELETE /announcements/:id`: Delete an announcement (Admin/Faculty roles).

## Appointments (`/appointments`)

*   `GET /appointments`: Get appointments (e.g., for a specific user or faculty).
*   `POST /appointments`: Create/request a new appointment.
*   `GET /appointments/:id`: Get details of a specific appointment.
*   `PUT /appointments/:id`: Update an appointment (e.g., confirm, reschedule).
*   `DELETE /appointments/:id`: Cancel/delete an appointment.

## Calendar Events (`/calendar-events`)

*   `GET /calendar-events`: Get all calendar events (with potential filtering by date range, type).
*   `POST /calendar-events`: Create a new calendar event (Admin/Faculty roles).
*   `GET /calendar-events/:id`: Get a specific calendar event.
*   `PUT /calendar-events/:id`: Update a calendar event.
*   `DELETE /calendar-events/:id`: Delete a calendar event.

## Campus Highlights (`/campus-highlights`)

*   `GET /campus-highlights`: Get all campus highlights.
*   `POST /campus-highlights`: Create a new campus highlight (Admin role).
*   `GET /campus-highlights/:id`: Get a specific campus highlight.
*   `PUT /campus-highlights/:id`: Update a campus highlight.
*   `DELETE /campus-highlights/:id`: Delete a campus highlight.

## Clubs (`/clubs`)

*   `GET /clubs`: Get a list of all clubs.
*   `POST /clubs`: Create a new club (Admin or designated roles).
*   `GET /clubs/:id`: Get details of a specific club.
*   `PUT /clubs/:id`: Update club information.
*   `DELETE /clubs/:id`: Delete a club.
*   `POST /clubs/:id/join`: Join a club.
*   `POST /clubs/:id/leave`: Leave a club.

## Events (Club/Campus Events) (`/events`)

*   `GET /events`: Get all events (can be filtered by club, date, etc.).
*   `POST /events`: Create a new event (Club admins, Campus admins).
*   `GET /events/:id`: Get details of a specific event.
*   `PUT /events/:id`: Update an event.
*   `DELETE /events/:id`: Delete an event.

## Faculty (`/faculty`)

*   `GET /faculty`: Get a list of all faculty members.
*   `POST /faculty`: Add a new faculty member (Admin role).
*   `GET /faculty/:id`: Get details of a specific faculty member.
*   `PUT /faculty/:id`: Update faculty information.
*   `DELETE /faculty/:id`: Remove a faculty member.

## Feedback (`/feedback`)

*   `GET /feedback`: Get all feedback submissions (Admin role).
*   `POST /feedback`: Submit new feedback.

## News (`/news`)

*   `GET /news`: Get all news articles.
*   `POST /news`: Create a new news article (Admin/Editor roles).
*   `GET /news/:id`: Get a specific news article.
*   `PUT /news/:id`: Update a news article.
*   `DELETE /news/:id`: Delete a news article.

## Presentations (`/presentations`)

*   `GET /presentations`: Get all presentations.
*   `POST /presentations`: Upload/create a new presentation.
*   `GET /presentations/:id`: Get a specific presentation.
*   `PUT /presentations/:id`: Update a presentation.
*   `DELETE /presentations/:id`: Delete a presentation.

## Search (`/search`)

*   `GET /search?query=<term>`: Perform a global search across different modules.

## File Uploads (`/uploads`)

*   `POST /uploads/image`: Endpoint for uploading images (e.g., profile pictures, highlight images).
    *   *(This is a common pattern; your actual implementation might vary, e.g., direct to cloud storage or specific routes per feature)*

---

**Note:** This is a simplified overview. Actual API endpoints might include more specific routes, query parameters for filtering and pagination, and detailed request/response body structures. Access to certain endpoints is restricted based on user roles (e.g., Admin, Faculty, Student).

<!-- TODO: For a more detailed API documentation (if you choose to create one), you would typically specify request/response bodies, headers, status codes, and more granular permissions for each endpoint. Tools like Swagger/OpenAPI can be used to generate interactive API documentation from your backend code. -->
