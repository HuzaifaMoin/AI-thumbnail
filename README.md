# AI Thumbnail Generator

Generate YouTube thumbnails from a video title. Pick a style, a color scheme and an aspect ratio, and the app creates an AI image with FLUX in under 10 seconds, then saves it to your personal gallery.

**Live demo:** https://ai-thumbnail-4xwn.vercel.app

## Features

- **5 styles:** Bold & Graphic, Tech/Futuristic, Minimalist, Photorealistic, Illustrated
- **8 color schemes:** vibrant, sunset, forest, neon, purple, monochrome, ocean, pastel
- **3 aspect ratios:** 16:9 (YouTube), 1:1 and 9:16 (Shorts / Reels)
- **Smart cropping:** FLUX returns a square image, so the prompt tells the model where the subject should sit, and Cloudinary crops it (16:9 uses `gravity: auto`; 9:16 places the image on a blurred, padded background)
- **Accounts:** register and log in with bcrypt-hashed passwords and server-side sessions stored in MongoDB
- **Private galleries:** every thumbnail belongs to one user; viewing and deleting check ownership on the server
- **YouTube preview:** see how the thumbnail looks in a YouTube feed before you use it

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, React Router, Axios, Motion |
| Backend | Node.js, Express 5, TypeScript, express-session + connect-mongo |
| Database | MongoDB with Mongoose |
| AI image model | FLUX.1 schnell on Cloudflare Workers AI |
| Image storage | Cloudinary |
| Hosting | Vercel (client and server) |

## How it works

1. The client sends the title, style, color scheme, aspect ratio and optional extra prompt to `POST /api/thumbnails/generate`.
2. The server builds one prompt from a style library, the color description and a composition hint for the chosen aspect ratio.
3. Cloudflare Workers AI runs FLUX.1 schnell (4 steps) and returns a 1024×1024 image.
4. The image is uploaded to Cloudinary and shaped with a delivery transformation for the chosen ratio.
5. The thumbnail record (owner, settings, image URL) is saved in MongoDB and shown in the gallery.

## API

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in (starts a session) |
| GET | `/api/auth/verify` | Check the current session |
| POST | `/api/auth/logout` | Log out |
| POST | `/api/thumbnails/generate` | Generate a thumbnail |
| GET | `/api/thumbnails/:id` | Get one of your thumbnails |
| DELETE | `/api/thumbnails/delete/:id` | Delete one of your thumbnails |
| GET | `/api/user/thumbnails` | List your thumbnails |

All routes except register and login require a session.

## Run locally

**Server** (`/server`), create a `.env` file:

```env
MONGODB_URI=
SESSION_SECRET=
CLIENT_URL=http://localhost:5173
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_API_TOKEN=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

```bash
cd server
npm install
npm start
```

**Client** (`/client`), create a `.env` file with `VITE_BASE_URL=http://localhost:3000` (your server URL), then:

```bash
cd client
npm install
npm run dev
```

## Credits

The landing page design is based on the Pixels template by PrebuiltUI. The thumbnail generator, auth, galleries and the whole backend are my own work.

## Author

**Huzaifa Moin** · [Portfolio](https://huzaifamoin.github.io) · [LinkedIn](https://www.linkedin.com/in/huzaifamoin/) · [GitHub](https://github.com/HuzaifaMoin)
