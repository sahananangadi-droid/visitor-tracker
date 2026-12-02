# 🚪 Visitor Tracker

A visitor entry system for recording who comes in and out of a place, such as an office or a building gate. Each visitor's photo is captured from the webcam and saved along with their name and purpose of visit.

## ✨ Features
- Add a visitor with name, purpose and a webcam photo
- Mark visitors as **IN** or **OUT** with one click
- Delete visitor records
- Dashboard showing total visitors, how many are IN and how many are OUT
- Search visitors as you type
- Data saved in a JSON file, so records stay after a restart

## 🛠️ Built with
- HTML, CSS and JavaScript (frontend)
- Node.js and Express (backend)
- Webcam capture with the browser's `getUserMedia` API
- JSON file for storage

## 🗂️ Project structure
```
visitor-tracker/
├── server.js          # Express server and API routes
├── package.json
├── public/
│   ├── index.html     # Page layout
│   ├── style.css      # Styling
│   └── script.js      # Camera, form and API calls
└── data/
    └── visitors.json  # Saved visitors
```

## 🔌 API routes
| Method | Route | What it does |
|---|---|---|
| GET | `/visitors` | Get all visitors |
| POST | `/visitors` | Add a visitor (name, purpose, photo) |
| PUT | `/visitors/:id` | Toggle a visitor between IN and OUT |
| DELETE | `/visitors/:id` | Delete a visitor |

## ▶️ How to run
1. Install [Node.js](https://nodejs.org).
2. Clone this repository:
   ```bash
   git clone https://github.com/sahananangadi-droid/visitor-tracker.git
   cd visitor-tracker
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   node server.js
   ```
5. Open **http://localhost:3000** in your browser and allow camera access.

## 📸 Screenshot
![Visitor Tracker screenshot](visitor.png)

## ⚠️ Notes
- This app needs a Node.js server, so it cannot run on GitHub Pages.
- Photos are stored as text inside `visitors.json`, which is fine for a learning project but not for large amounts of data.
- There is no login, so it's meant for learning and demos, not for real security use.

## 🔮 Future ideas
- Login for the security desk
- Store photos as files or in a database
- Record the exit time when a visitor leaves
- Export visitor records to CSV

## 👩‍💻 Author
**Sahana N Angadi**, B.Tech CSE student at REVA University
GitHub: [@sahananangadi-droid](https://github.com/sahananangadi-droid)
