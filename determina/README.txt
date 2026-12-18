Determina website

1. Upload to hosting
Upload all contents of the website/ folder to your hosting web root (for example public_html/). index.html must be in the web root and the assets/ folder beside it.

2. Source files
The source/ folder contains the React/Vite source, intended for developers to edit. Main page text: source/src/App.jsx. Styling: source/src/styles.css. Images: source/public/assets/. The files in website/ are production build output and the JavaScript is minified.

3. Rebuild after edits
Install Node.js, open a terminal in source/, run npm ci then npm run build. Upload all contents of source/dist/client/ to the host web root. The original build uses /assets/ paths and assumes deployment at the domain root.

Google Fonts needs internet access. The BOT and LINE links also point to external services.
