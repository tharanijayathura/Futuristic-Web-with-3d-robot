# Futuristic Web with 3D Robot

Interactive agency-style website featuring a 3D robot hero, smooth animations, and modern UI — built with React, Vite, and Three.js via `@react-three/fiber`.

## Features

- Interactive 3D robot model with camera and head tracking
- Smooth UI animations with Framer Motion
- Responsive layout and navigation (Home, Services, Projects, Contact)
- Fast dev/build pipeline powered by Vite

## Tech Stack

- React 19, Vite 7
- Three.js, `@react-three/fiber`, `@react-three/drei`
- Framer Motion
- React Router

## Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Preview the production build
npm run preview
```

By default Vite serves on port 5173; if busy, it will choose the next available port (e.g., 5174).

## Assets

- 3D model: place at `public/models/robo.glb`.
- Large assets (>50 MB) are supported but consider using [Git LFS](https://git-lfs.github.com/) to manage them efficiently.

## Project Structure

```
eslint.config.js
index.html
package.json
vite.config.js
public/
	models/
src/
	App.css
	App.jsx
	index.css
	main.jsx
	assets/
	components/
		Footer.jsx
		Hero3D.jsx
		Navbar.jsx
	pages/
		Contact.jsx
		Home.jsx
		Projects.jsx
		Services.jsx
	styles/
		global.css
```

## Deployment

- Run `npm run build` to generate the `dist/` folder.
- Host `dist/` on any static hosting provider (Netlify, Vercel, GitHub Pages).

## Credits

Inspired by interactive 3D web experiences and refined for agency-style presentations.
