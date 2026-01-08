# Cloudflare Pages Demo

This is a simple web project created to demonstrate the deployment process on **Cloudflare Pages**. It serves as a basic "Hello World" template featuring a standard directory structure for static assets.

## Project Structure

The project is organized as follows to ensure compatibility with Cloudflare's build system:

- `index.html`: The main entry point of the website.
- `css/`: Contains `style.css` for visual styling.
- `js/`: Contains `script.js` for basic functionality.
- `images/`: Stores image assets used within the site.

## How to Deploy

1. Log in to your [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Navigate to **Workers & Pages**.
3. Click **Create a project** > **Connect to Git**.
4. Select this repository (`cloudflare_pages_demo`).
5. In the build settings, leave the **Build command** empty and set the **Build output directory** to the root (default).
6. Click **Save and Deploy**.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Cloudflare Pages (Hosting)