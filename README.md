# Aryan Sunil Rajmane — MERN Portfolio

React (Vite) + Node/Express + MongoDB (Mongoose).

## Run it locally
```bash
npm run install:all        # installs root, server and client
cp server/.env.example server/.env   # (Windows: copy server\.env.example server\.env)
npm run dev                # API on :5000, site on http://localhost:5173
```
MongoDB is optional while developing: if it is not running, the API serves the built-in project data and only logs contact messages. With MongoDB (local or Atlas) set `MONGODB_URI` in `server/.env` — the first start seeds the projects, and contact-form messages are saved in the `messages` collection.

## Production
```bash
npm run build && npm start   # Express serves the built React app + API on :5000
```
Deploy the same way on Render / Railway, with MongoDB Atlas for the database.

## Edit your content
| What | File |
|---|---|
| Name, intro, rotating hero words, skills, email, GitHub, LinkedIn | `server/data/profile.js` |
| Projects, descriptions, screenshots, "how I built it" steps | `server/data/projects.js` |
| Images / videos | `client/public/media/` |
| Colours & fonts | top of `client/src/styles.css` |

After editing `projects.js` while using MongoDB, run `npm run seed` to refresh the database.
Add GitHub/LinkedIn links in `profile.js` — they appear in the Contact section automatically.

## Adding more screenshots
Drop images into `client/public/media/gallery/<project-name>/` (for example `gram-vikas-sevak/`). They appear on that project page automatically after restarting the server.
Name them `01-sign-in.png`, `02-home.png` … (the name becomes the title) and optionally add a `captions.json` to explain what each feature does. Each folder has a README.txt with a list of suggested screens.

## Getting contact-form messages
1. **Database:** set `MONGODB_URI` (MongoDB Atlas free tier works). Messages are stored in the `messages` collection — view them in Atlas → Browse Collections.
2. **Email (recommended):** in `server/.env` uncomment `SMTP_USER` and `SMTP_PASS`. For Gmail, turn on 2-Step Verification and create an App Password at https://myaccount.google.com/apppasswords. Every message is then emailed to you, and "Reply" goes straight to the visitor.
If neither is set up, the form tells the visitor to email you directly instead of pretending the message was sent.
