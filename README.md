#  DecodeLabs Full Stack Internship — Vikas Pandey
### Batch 2026 | Powered by DecodeLabs

[![Made with Node.js](https://img.shields.io/badge/Backend-Node.js-green)](https://nodejs.org)
[![Made with HTML CSS JS](https://img.shields.io/badge/Frontend-HTML%20CSS%20JS-orange)](https://developer.mozilla.org)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

##  About Me

**Vikas Pandey** — Full Stack Developer & CS Undergraduate  
🎓 Indian Institute of Information Technology, Manipur (2023–2027)  
📧 vikaspandey131118@gmail.com  
🐙 [github.com/vikas1311code](https://github.com/vikas1311code)  
💼 [fiverr.com/vikky2811](https://fiverr.com/vikky2811)

---

## 📁 Repository Structure

```
DecodeLabs-Internship-Fullstack-Development/
├── frontend/          # Project 1 — Responsive Frontend Interface
│   └── index.html
├── backend/           # Project 2 — Backend API Development
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── package.json
└── README.md
```

---

##  Project 1 — Responsive Frontend Interface

> **Goal:** Build a responsive, pixel-perfect portfolio frontend using pure HTML, CSS & JavaScript. No frameworks.

###  Features
- 🎬 Loading screen animation
- 🖱️ Custom animated cursor with glow trail
- ✨ Canvas-based particle system (vanilla JS)
- ⌨️ Typewriter effect in hero section
- 📊 Skill bars animated on scroll (Intersection Observer)
- 🃏 3D tilt effect on project cards
- 📱 Fully responsive — mobile, tablet, desktop
- 🍔 Hamburger menu with smooth animation
- 📩 Contact form with floating label animation
- 🎨 2025 color palette — Mocha `#A5856E`, Ethereal Blue `#A0D4E0`, Moonlit Grey `#F2F0EA`

###  Tech Stack
`HTML5` `CSS3` `Vanilla JavaScript` `CSS Grid` `Flexbox`

###  How to Run
```bash
# Option 1: Just open in browser
open frontend/index.html

# Option 2: VS Code Live Server (recommended)
# Install Live Server extension → Right click index.html → Open with Live Server
```

---

##  Project 2 — Backend API Development

> **Goal:** Build a RESTful backend API that handles contact form submissions from Project 1.

### ✅ Features
- 🔌 RESTful API with GET & POST endpoints
- 🛡️ Input validation (Gatekeeper Rule — syntactic + semantic)
- 📊 Proper HTTP status codes (200, 201, 400, 404, 429, 500)
- 🚦 Rate limiting — Circuit Breaker pattern
- 🔗 CORS configured for frontend connection
- 📝 Request logger middleware
- ⚡ Global error handler

###  Tech Stack
`Node.js` `Express.js` `REST API` `JSON`

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/api/contact/message` | Submit contact form |
| GET | `/api/contact/messages` | Get all messages |
| GET | `/api/portfolio/info` | Get developer info |
| GET | `/api/portfolio/projects` | Get projects list |
| GET | `/api/portfolio/skills` | Get skills list |

### How to Run
```bash
# Step 1 — Go to backend folder
cd backend

# Step 2 — Install dependencies
npm install

# Step 3 — Start server
npm run dev

# Server runs at → http://localhost:3000
```

### Frontend + Backend Connected
Project 1 contact form sends data to Project 2 API:
```
User fills form → POST /api/contact/message → 201 Created ✅
```

---

##  Skills Demonstrated

| Skill | Project |
|-------|---------|
| Semantic HTML5 | P1 |
| CSS Grid & Flexbox | P1 |
| Responsive Design (Mobile-First) | P1 |
| Vanilla JS & DOM Manipulation | P1 |
| Canvas API (Particles) | P1 |
| Intersection Observer API | P1 |
| Node.js & Express | P2 |
| RESTful API Design | P2 |
| Input Validation & Error Handling | P2 |
| CORS & Middleware | P2 |
| HTTP Status Codes | P2 |
| Full Stack Integration | P1 + P2 |

---

*Built with 💪 by Vikas Pandey | DecodeLabs Internship 2026*
