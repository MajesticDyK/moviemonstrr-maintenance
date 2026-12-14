# MovieMonstrr Maintenance Page

Responsive static maintenance page implemented from the supplied 1536×864 visual reference.

## Preview
Open `index.html` locally. `assets/` contains the official wordmark treatment and the mascot cinema artwork crop from the approved reference.

## Oracle VPS deployment
Copy this folder to `/var/www/moviemonstrr-maintenance/`, then point the Nginx server block's `root` to that directory and use `index index.html;`.

The page is static; no database or backend is required. Replace the social link placeholders with the official MovieMonstrr profile URLs before publishing.
