# Today I Learned!

A community-driven web app where users can share interesting facts and things they've learned. Browse facts by category, submit your own, and vote on others' contributions.

## Live Demo

Deployed on Netlify: [today-i-really-learned.netlify.app](https://today-i-really-learned.netlify.app)

## Features

- **Browse facts** — View a feed of interesting facts shared by the community
- **Filter by category** — Narrow down facts by topic using the category sidebar
- **Submit new facts** — Share something you learned with a source link and category
- **Vote on facts** — React with 👍 Interesting, 🤯 Mindblowing, or ⛔ Not true
- **Disputed facts** — Facts with more "Not true" votes than positive votes are flagged

## Tech Stack

- **Frontend:** React (Create React App)
- **Styling:** Custom CSS with a dark theme
- **Fonts:** [Coiny](https://fonts.google.com/specimen/Coiny) & [Sono](https://fonts.google.com/specimen/Sono) via Google Fonts
- **Hosting:** Netlify

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/today-i-really-learned.git
   cd today-i-really-learned
Install dependencies:

npm install
Start the development server:

npm start
Open http://localhost:3000 in your browser.

Deployment
This project is deployed automatically via Netlify. Any push to the main branch triggers a new deployment.

Project Structure
```bash
├── index.html              # Main HTML entry point
├── logo.png                # App logo
├── asset-manifest.json     # Build asset manifest
└── static/
    ├── css/                # Compiled CSS
    └── js/                 # Compiled JavaScript (React bundle)
