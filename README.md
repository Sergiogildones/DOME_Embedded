# DOME Embed POC

Minimal static site for testing the published University Info Map Experience Builder app in an iframe.

## GitHub Pages
1. Create a **public** GitHub repository (for example `dome-embed-poc`).
2. Upload `index.html` and `README.md` to the repository root on the `main` branch.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, `main`, `/ (root)`, then save.
4. Open the GitHub Pages URL shown in Settings > Pages.

## Tests
- Open the default DOME map.
- Enter a building OBJECTID to test URL-based selection.
- Switch to a narrow viewport preview.
- Open full DOME to compare embedded vs standalone behaviour.

The `data_s` source ID is based on a previously observed DOME URL. It may need updating if the Experience Builder data source changes. This page does not bypass sharing or iframe restrictions.

Do not commit ArcGIS access tokens, passwords, or private data to the repository.
