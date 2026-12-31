# Siam Native Recovery website: deployment

This is the enhanced STOP/Djvu-focused static website, ready for GitHub Pages. No build process or dependencies are required.

## Recommended: deploy without overwriting your application source

1. Open https://github.com/mohamedsiam2-ai/STOP-DJVU-Repair-Files
2. Create a branch named `website` from the default branch (or use a separate repository if you prefer).
3. Upload the contents of this ZIP (not the outer ZIP file) to the **root** of the `website` branch. Do not delete existing app files from your default branch.
4. Open repository **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `website`, folder `/(root)`, then **Save**.
5. Wait for Pages to publish, then open https://mohamedsiam2-ai.github.io/STOP-DJVU-Repair-Files/
6. Check all pages and download links. If your repository name or Pages address changes, update canonical/og URLs in HTML and `sitemap.xml` / `robots.txt`.

## Google Search

1. Open https://search.google.com/search-console
2. Add a **URL-prefix** property for your published GitHub Pages URL.
3. Verify ownership using an available method (typically an HTML verification file uploaded to the published Pages root).
4. Use URL Inspection to request indexing of the homepage. Submit `sitemap.xml` in the Sitemaps section.
5. Indexing is not guaranteed and may take days to weeks.

## Before publishing

- Check the current release actually supports the features described; descriptions intentionally use qualified language.
- Add a real YouTube video URL when available. No placeholder or invented video link is included.
- Add genuine screenshots or test evidence as available.
- If a custom domain is used, update absolute URLs and canonical tags.

Visual in this file was generated with Microsoft Copilot.

## Positioning
The primary use case is partial reconstruction of photos and videos damaged by STOP/Djvu ransomware. The site explicitly does not claim decryption or guaranteed results. The hero image is conceptual artwork, not a real before/after recovery test.

## SEO v3 update instructions
This package adds two focused educational guides and updates the homepage/navigation and sitemap. In the existing `website` branch, upload all files in this package, replacing matching website files. Do not delete your existing Google Search Console verification HTML file. Keep the `.nojekyll` file. This update does not include a YouTube embed because the video URL was not provided; add it when available. After deployment, inspect the two new URLs in Google Search Console. Avoid requesting indexing repeatedly.
