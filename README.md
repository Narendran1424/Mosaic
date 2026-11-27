# Mosaic – Music Artists & Creative Collaboration Platform

Mosaic is a front-end web project designed to connect music artists and creative professionals. It provides a place for artists to create profiles, discover other artists, explore collaboration projects, and publish their own projects.

## Features

### Home page
- Landing page introducing the Mosaic platform.
- Animated typing text.
- Featured agency, artist, and project cards.
- Image sliders and hover effects.
- Artist/project/agency collaboration section.
- “Who We Are” introduction section.

### Authentication
- Login form with input validation.
- New-user registration.
- Forgot/reset-password interface.
- Logout confirmation.
- EmailJS integration in the registration flow.

### Multi-step artist registration
- Registration is organised into multiple steps.
- Collects account and artist information, preferences, skills, and work-style details.
- Registered users are treated as artists on the platform.

### Artists
- Displays the artists available on the platform.
- Includes artist browsing and filtering UI.
- Selecting an artist opens the artist detail page.

### Projects
- Displays available collaboration projects.
- Includes project search, filters, and sorting UI.
- Selecting a project opens its detail page.
- Registered users can use the project-posting page to add a project.

### Data handling
- Preloaded artist and project information is organised as local JSON data.
- Registration and login state use browser `sessionStorage`.
- The project currently demonstrates front-end/session-based data handling; it does not use a production backend or database.

## Technology stack

- HTML5
- CSS3
- JavaScript
- Bootstrap
- EmailJS (email integration)
- JSON (preloaded sample data)
- Browser `sessionStorage`

## Project structure

```text
Mosaic/
├── assets/
│   ├── bootstrap/
│   ├── css/
│   ├── images/
│   └── js/
├── index.html
├── artist.html
├── artist-detail.html
├── projects.html
├── project-detail.html
├── post-project.html
└── register.html
```

## Run the project locally

1. Clone or download this repository:

   ```bash
   git clone https://github.com/Narendran1424/Mosaic.git
   ```

2. Open the project folder in Visual Studio Code.
3. Run `index.html` using the **Live Server** extension, or serve the folder using another local web server.
4. Navigate through the pages using the site navigation.

Using a local web server is recommended so that relative assets and JavaScript files load consistently.

## Important notes

- This is a front-end demonstration project. User accounts and projects are not stored in a secure, persistent backend database.
- `sessionStorage` is temporary browser-session storage. Data may be lost when the browser session ends.
- Do not use real passwords or sensitive personal information with this demo.
- Client-side password storage and password-reset logic are not suitable for production. A production version should use a secure backend, hashed passwords, server-side authorization, and a genuine email-verification/reset-token flow.
- EmailJS configuration (service ID, template ID, and public key) must be configured correctly for email functionality. Never expose private credentials in client-side code.

## Future improvements

- Add a backend API and persistent database.
- Implement secure authentication and email verification.
- Store artist profiles and projects in the database.
- Add profile editing and project management.
- Add server-side validation and authorization.
- Add automated browser and responsive-layout testing.

## Author

**Narendran G**

GitHub: [Narendran1424](https://github.com/Narendran1424)


