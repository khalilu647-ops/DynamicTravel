# Dynamic Travel and Tours website

A static website. No build step, no server needed.

## Files
- `index.html` the page structure
- `style.css` the design
- `script.js` the website and admin panel code
- `data.js` all the content: prices, fares, tours, visas, hotels, airlines, images, WhatsApp number, address

## Put it live on GitHub Pages
1. Create a new repository on GitHub (for example `dynamic-travel`).
2. Upload all four files to the main branch (Add file, then Upload files).
3. Open Settings, then Pages. Under Source choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/dynamic-travel/`.
5. To use your own domain, add it under Settings, then Pages, then Custom domain, and point your domain's DNS to GitHub Pages.

## Edit prices and content later
1. Open your live site and add `#admin` to the end of the address, for example `https://YOUR-USERNAME.github.io/dynamic-travel/#admin`.
2. Change anything: tours, group fares, visas, hotels, airlines, WhatsApp number, address.
3. Press **Download data.js**. Do not refresh the page before pressing it.
4. In your GitHub repository, upload the downloaded `data.js` and replace the old one.
5. The site updates in about a minute.

Note: anyone can open `#admin`, but it only changes a copy on their own computer. Nobody can change your live site without access to your GitHub repository.
