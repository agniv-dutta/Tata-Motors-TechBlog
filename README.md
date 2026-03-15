# Tata Motors Tech Blog

A modern tech blog portal for Tata Motors, built with React 18 & Material UI. Features role-based auth (employee/admin), a Markdown blog editor with formatting toolbar, personal blog management, and curated articles on EVs, autonomous driving, sustainability & connected mobility. Deployed on Vercel.

---

## Features

- **Public Article Feed** — Browse curated articles across five technology categories: Electric Vehicles, Autonomous Driving, Sustainability, Connectivity, and Safety.
- **Role-Based Authentication** — Login / Sign-up system with two roles: `employee` (publish & manage own blogs) and `admin` (elevated access). Session is persisted via `localStorage`.
- **Protected Routes** — `PublishBlog` and `MyBlogs` pages are gated behind authentication; admin-only routes redirect unauthorized users.
- **Rich Markdown Blog Editor** — Formatting toolbar with Bold, Italic, Underline, Strikethrough, Code, Bullet/Numbered Lists, Indent, and text alignment. Content is rendered via `react-markdown`.
- **My Blogs Dashboard** — Authors can view, edit, and delete their own published posts.
- **Responsive UI** — Built on Material UI v7 with a custom Tata Motors blue (`#0066cc`) theme, rounded cards, and Inter/Roboto typography.
- **Vercel Deployment** — `vercel.json` includes SPA catch-all rewrites for client-side routing.

---

## Tech Stack

| Layer | Library / Tool |
|---|---|
| UI Framework | React 18 |
| Component Library | Material UI (MUI) v7 + Emotion |
| Routing | React Router DOM v6 |
| Markdown Rendering | react-markdown v10 |
| State / Persistence | React Context API + localStorage |
| Deployment | Vercel |
| Bundler | Create React App (react-scripts 5) |

---

## Project Structure

```
tata-motors-techblog/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.js          # Top nav with auth-aware links
│   │   ├── Footer.js          # Site footer
│   │   ├── ArticleCard.js     # Card component for article listings
│   │   ├── Hero.js            # Homepage hero banner
│   │   └── ProtectedRoute.js  # Role-based route guard
│   ├── contexts/
│   │   └── AuthContext.js     # Auth state, login, signup, logout
│   ├── data/
│   │   └── articles.js        # Seed articles (static data)
│   ├── pages/
│   │   ├── HomePage.js        # Article feed + hero
│   │   ├── ArticlePage.js     # Full article reader
│   │   ├── AboutPage.js       # About page
│   │   ├── AuthPage.js        # Login / Sign-up forms
│   │   ├── PublishBlogPage.js # Authenticated blog editor
│   │   └── MyBlogsPage.js     # Author's blog management table
│   ├── styles/
│   │   └── App.css
│   ├── App.js                 # Theme config + route definitions
│   └── index.js
├── vercel.json                # SPA rewrite rules
└── package.json
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 16
- npm ≥ 8

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/tata-motors-techblog.git
cd tata-motors-techblog

# Install dependencies
npm install
```

### Run locally

```bash
npm start
```

Opens at [http://localhost:3000](http://localhost:3000).

### Build for production

```bash
npm run build
```

Output goes to the `build/` directory.

---

## Demo Credentials

| Role | Email | Password |
|---|---|---|
| Employee | `employee@tatamotors.com` | `password123` |
| Admin | `admin@tatamotors.com` | `admin123` |

> **Note:** Authentication uses `localStorage` for demo purposes. Passwords are stored in plain text in browser storage — do not use real credentials or deploy this auth system to production without a proper backend.

---

## Pages & Routes

| Route | Access | Description |
|---|---|---|
| `/` | Public | Homepage with hero and article feed |
| `/article/:slug` | Public | Full article reader |
| `/about` | Public | About page |
| `/login` | Public | Login / Sign-up |
| `/publish` | Employee / Admin | Markdown blog editor |
| `/my-blogs` | Employee / Admin | Manage own published posts |

---

## Deployment

The project is configured for Vercel with client-side routing support:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

To deploy:

```bash
npm install -g vercel
vercel
```

---

## Article Categories

- Electric Vehicles
- Autonomous Driving
- Sustainability
- Connectivity
- Safety

The app will open at [http://localhost:3000](http://localhost:3000)

## Building for Production

```bash
npm build
```

## Features

- Responsive design
- Article listing and detail pages
- Dynamic article data
- Modern UI with gradient hero section
- About page
- Footer with social links

## Technologies Used

- React 18
- React Router v6
- CSS3
- JavaScript ES6+

## Contributing

Feel free to fork this project and submit pull requests.

## License

© 2025 Tata Motors. All rights reserved.
