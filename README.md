<h1 align="center">ShareMe</h1>

<p align="center">
  A Pinterest-style image sharing app built with React, Tailwind CSS and Sanity.
  Sign in with Google, post images, browse by category, save pins and comment.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white" />
  <img alt="Sanity" src="https://img.shields.io/badge/Sanity-v2-F03E2F?logo=sanity&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-2-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Google OAuth" src="https://img.shields.io/badge/Google-OAuth-4285F4?logo=google&logoColor=white" />
</p>

---

## Features

- **Google sign-in.** A user document is created in Sanity the first time someone signs in.
- **Masonry feed** of all pins, newest first, that adapts its column count to the screen width
- **13 categories** (cars, fitness, wallpaper, food, nature, travel and more) with a filtered feed for each
- **Create a pin** with a title, description, destination link, category and image (PNG, JPEG, SVG, GIF or TIFF), uploaded to Sanity's asset store
- **Save pins** and see them on your profile
- **Comments** on every pin
- **Search** across pin titles, categories and descriptions
- **Pin detail page** with "more like this" pins from the same category
- **User profiles** with tabs for created and saved pins
- Delete your own pins

## Architecture

```mermaid
flowchart LR
    A[React app<br/>frontend_sanity] -- "GROQ queries and mutations" --> B[(Sanity Content Lake)]
    A -- "OAuth" --> C[Google Identity]
    D[Sanity Studio<br/>backend_sanity] -- "schemas and content editing" --> B
```

There is no custom server. The React app reads with GROQ queries (all in `src/utils/data.js`) and writes through the Sanity client. Sanity Studio is used to define the schemas and manage content.

## Content model

| Type | Fields |
| --- | --- |
| `user` | `userName`, `image` |
| `pin` | `title`, `about`, `destination`, `category`, `image`, `userId`, `postedBy`, `save[]`, `comments[]` |
| `comment` | `postedBy`, `comment` |
| `save` | `postedBy`, `userId` |
| `postedBy` | Reference to a `user` |

## Repository layout

```
Project_shareme_social_media/
├── frontend_sanity/      # React app (Create React App with CRACO for Tailwind)
│   └── src/
│       ├── container/    # Home (layout and sidebar) and Pins (feed routes)
│       ├── components/   # Feed, Pin, PinDetail, CreatePin, Search, UserProfile, Login, ...
│       ├── utils/data.js # Categories and every GROQ query
│       └── client.js     # Sanity client and image URL builder
└── backend_sanity/       # Sanity Studio v2
    └── schemas/          # user, pin, comment, save, postedBy
```

## Getting started

**Requirements:** Node.js 16, a free [Sanity](https://www.sanity.io/) project, and a Google OAuth client ID.

```bash
git clone https://github.com/osamaayub/Project_shareme_social_media.git
cd Project_shareme_social_media
```

### 1. Sanity Studio

```bash
cd backend_sanity
npm install
npm start          # Studio at http://localhost:3333
```

Set your own project ID in `backend_sanity/sanity.json`, and add `http://localhost:3000` to the project's CORS origins (with credentials allowed) in the Sanity dashboard.

### 2. React app

```bash
cd frontend_sanity
npm install
```

Create `frontend_sanity/.env`:

```env
REACT_APP_SANITY_PROJECT_ID=<your sanity project id>
REACT_APP_SANITY_TOKEN=<sanity token with write access>
REACT_APP_GOOGLE_API_TOKEN=<google oauth client id>
```

```bash
npm start          # http://localhost:3000
npm run build
```

`public/_redirects` handles client-side routing on Netlify.

## Known limitations

- **Google sign-in library is retired.** `react-google-login` uses Google's old Sign-In JavaScript library, which Google has shut down for new clients. Moving to `@react-oauth/google` (Google Identity Services) is the fix.
- **Write token in the browser.** Because there is no server, the Sanity write token is bundled into the client, so anyone can read it from the built JavaScript. A small API route (for example a serverless function) should hold the token and do the writes.
- Sanity Studio v2 and Create React App 4 are both end of life. Upgrading to Studio v3 and Vite would bring it up to date.

## Credits

Built by following a JavaScript Mastery tutorial.

## Author

**Osama Ayub**, Full-Stack Developer. [Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub)
