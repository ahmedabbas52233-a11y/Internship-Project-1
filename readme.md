# Internship Project 1: Front End for the DecodeLabs API

Multi-page front end built during my DecodeLabs full-stack internship (2026). It talks to the REST API from [Internship-Project-2](https://github.com/ahmedabbas52233-a11y/Internship-Project-2), so you can create users, send contact messages and watch live counts from the browser.

**Live site:** https://ahmedabbas52233-a11y.github.io/Internship-Project-1/

The live site needs the Project 2 API to be running for the dashboard and forms to work. The pages, layout and animations work without it.

## Features

- Four pages: Home, Projects, API Playground and Contact
- Canvas particle background that reacts to the mouse, with no libraries
- API status indicator in the nav, based on `GET /api/health`
- Dashboard with user, post and contact counts that refreshes every 30 seconds
- Forms that create users and contact messages through the API and show the JSON response
- Toast notifications, loading states and scroll reveals with `IntersectionObserver`
- Responsive layout with CSS Grid, Flexbox and custom properties

## Tech stack

| Layer | Technology |
|-------|-----------|
| Markup | Semantic HTML5 |
| Styling | CSS3 custom properties, Grid, Flexbox, `backdrop-filter` |
| Scripting | Vanilla JavaScript (ES6 classes), Fetch API, Canvas 2D |
| Back end | [Internship-Project-2](https://github.com/ahmedabbas52233-a11y/Internship-Project-2): Node.js, Express, MongoDB |
| Hosting | GitHub Pages |

## API endpoints used

| Endpoint | Method | Used for |
|----------|--------|----------|
| `/api/health` | GET | API and database status in the nav |
| `/api/contact` | POST | Contact form |
| `/api/users` | POST | Create a user |
| `/api/users` | GET | User count on the dashboard |
| `/api/posts` | GET | Post count on the dashboard |

## Run it locally

1. Start the API from Internship-Project-2:
   ```bash
   git clone https://github.com/ahmedabbas52233-a11y/Internship-Project-2.git
   cd Internship-Project-2
   npm install
   npm run dev
   ```
2. In this repo, point `API_BASE_URL` in `js/main.js` at your API:
   ```js
   const CONFIG = {
       API_BASE_URL: 'http://localhost:3000/api',
   };
   ```
3. Open `index.html` with a local server such as the VS Code Live Server extension.

## Project structure

```
Internship-Project-1/
├── index.html        Home page
├── projects.html     Project list and architecture diagram
├── playground.html   API playground and dashboard
├── contact.html      Contact form
├── css/style.css     Styles and design tokens
├── js/main.js        Particle system, API client and UI logic
└── assets/           Icons and images
```

## Contributing

Issues and pull requests are welcome. Good first contributions:

- Add a setting to switch the API URL without editing `js/main.js`
- Add visible keyboard focus styles to buttons and nav links
- Pause the particle animation when `prefers-reduced-motion` is set

## License

MIT. See [LICENSE](LICENSE).
