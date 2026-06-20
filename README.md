# Mise en Place — AI Recipe Studio

A beautiful, responsive AI-powered recipe generator using Google Gemini.

## Setup

1. Open `index.html` in any modern browser — no build step needed.
2. Your Gemini API key is already embedded in the file.

## Features
- Ingredient-based recipe generation
- Cuisine & dietary preference filters
- Adjustable servings (1–10)
- Max cooking time selector
- Ingredients list, step-by-step method, chef's tips, nutrition info
- Print, copy to clipboard, regenerate
- Fully responsive (mobile + desktop)
- No dependencies to install — uses CDN Tailwind CSS

## Deployment
Drop `index.html` on any static host:
- **Netlify**: drag & drop the folder
- **Vercel**: `vercel --prod`
- **GitHub Pages**: push and enable Pages
- **Any web server**: upload `index.html`

## Customization
- Change `GEMINI_API_KEY` at the top of the `<script>` block
- Adjust cuisine/diet tag options in the HTML
- Modify colors in `tailwind.config` section
