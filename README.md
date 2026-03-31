# Fetch Images Web App

A lightweight client-side web app to search for and display high-quality images
from an image API. Users can enter search terms, fetch results, and load more
images dynamically with an infinite-scroll style interaction.

## 🧩 Project Structure

- `index.html` — HTML markup and root structure.
- `main.js` — app initialization, event binding, and application workflow.
- `src/css/` — styling modules including layout, forms, buttons, loader and
  reset.
- `src/js/` — JavaScript logic:
  - `pixabay-api.js` (abstracted API client module)
  - `render-functions.js` (rendering UI card markup, notifications, and list
    updates)
- `public/` — static assets support (if used during deployment).

## 🚀 Features

- Search images by keyword
- Display image cards with metadata (tags, likes, views, downloads, etc.)
- "Load more" button for paginated result loading
- Responsive design for mobile and desktop
- Loader animation while data is fetched

## 🛠️ Installation

1. Clone the repository:

```bash
git clone https://github.com/d-levchenko/fetch-images.git
cd fetch-images
```

2. Install dependencies (if used with bundler / local server):

```bash
npm install
```

3. Start local development server:

```bash
npm run dev
```

4. Open browser at `http://localhost:5173` (or the URL shown in terminal).

## ▶️ Usage

1. Type one or more search terms in the query input.
2. Press the search button or submit the form.
3. View cards with image previews and metadata.
4. Click "Load more" to append additional results.

## 🔧 Customization

- Update `src/js/pixabay-api.js` to configure API endpoint, query params, and
  keys.
- Modify `render-functions.js` for card layout, text labels, or additional data
  fields.
- Adjust CSS files in `src/css/` for brand colors, spacing, and typography.

## 🧪 Testing

This project is structured for manual UI testing in the browser. Add test
tooling as needed (Jest, Cypress, Playwright) for automated coverage.

## 📦 Build

If the project uses Vite (based on `vite.config.js`):

```bash
npm run build
```

## 📝 Notes

- The app is API-agnostic: swap the image source endpoint in
  `src/js/pixabay-api.js` and maintain existing UI behavior.
- Includes accessibility-friendly notifications and keyboard-friendly form
  submit behavior.
