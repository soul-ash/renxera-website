# RenXera: GitHub Pages setup

A static export with the company logo and rounded 4:5 portrait placeholders. No installation, build tools, database or form service are required.

## Files

| File | Purpose |
| --- | --- |
| index.html | Page content and CSS |
| assets/renxera-logo.webp | Supplied company logo |
| assets/ali.jpg | Independently replaceable portrait for Seyyed Ali Sadat |
| assets/koami.jpg | Independently replaceable portrait for Koami Soulemane Hayibo |
| .nojekyll | Serve static files directly |

The ZIP has index.html and assets/ at its root. Upload these contents, not the ZIP or an enclosing folder.

## Publish

1. Sign in to GitHub. Create a repository named renxera-website under your own account or the company's existing organization. Select Public for free GitHub Pages and initialize with a README.
2. Extract this ZIP. In the repository use Add file > Upload files. Upload index.html, assets/ and README.md to the repository root, retaining the assets folder. Commit to main.
3. Include .nojekyll. If your computer hides it, use Add file > Create new file on GitHub and name the file .nojekyll; add a newline and commit.
4. Open repository Settings > Pages. Set Source: Deploy from a branch; Branch: main; Folder: / (root). Save.
5. Open the exact website address displayed there. With this repository name it is normally https://OWNER.github.io/renxera-website/. OWNER is the GitHub account or organization that owns the repository. Publication can take up to 10 minutes. Check the logo, photos and section links.

## Connect your Squarespace domain

Replace example.com with your actual domain; keep its registration with Squarespace.

1. First verify ownership in the GitHub owner's settings. For personal accounts: profile picture > Settings > Pages > Add a domain. For organizations: organization > Settings > Pages > Add a domain. Enter example.com. Add the exact TXT record GitHub provides in Squarespace's domain DNS settings, then click Verify in GitHub. Retain the TXT record.
2. In the WEBSITE REPOSITORY'S Settings > Pages > Custom domain, enter www.example.com and Save. Do this before pointing the website DNS records to GitHub. GitHub creates a CNAME file in the repository; retain it during later updates.
3. In Squarespace: domains dashboard > your domain > DNS. Save a copy of the old records. Replace conflicting website A/AAAA/CNAME records at @ and www. Preserve email MX, SPF, DKIM, DMARC, domain-verification and unrelated subdomain records.
4. Add these website records:

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | OWNER.github.io |

The CNAME uses the GitHub OWNER, without https://, repository name or path. Correct or remove old AAAA records at @/www that still direct IPv6 visitors to the previous host. No nameserver transfer is required.

5. DNS updates can take 24-48 hours. Return to GitHub Settings > Pages and enable Enforce HTTPS when the certificate is ready. GitHub says this option may take up to 24 hours to become available.
6. Test both https://example.com and https://www.example.com. With this configuration the root domain redirects to www.

## Replace the founder images

Each founder has an independent image, with automatic PNG/JPG support:

| Founder | Accepted filename in assets/ |
| --- | --- |
| Seyyed Ali Sadat | ali.png or ali.jpg |
| Koami Soulemane Hayibo | koami.png or koami.jpg |

The included placeholders are ali.jpg and koami.jpg. The page first tries the matching PNG and falls back to JPG when no PNG exists. If both formats are present, PNG takes priority. Use lowercase names and extensions. No HTML or CSS changes are required to switch between these two formats.

To update an existing GitHub site:

1. Replace your repository's index.html with the corrected index.html from this package. This is necessary: the old HTML still references the combined placeholder image.
2. Copy your actual portraits into assets/ using the matching names above. For JPG, replace the included JPG. For PNG, add the matching PNG; it overrides the JPG automatically.
3. Preserve your existing CNAME file and domain settings. This package deliberately leaves your custom-domain configuration alone.
4. Commit the updated HTML and image files. Once GitHub Pages finishes deploying, hard-refresh with Ctrl+F5 if your browser still shows old photos.
5. The obsolete team-placeholders.png is no longer referenced and may be removed after the updated page works.

Both frames have a 4:5 width-to-height ratio and 12px rounded corners. Images around 800 x 1000 pixels suit the frame. Other dimensions work; object-fit:cover crops without stretching. Actual JPG and PNG files are accepted; do not merely change an image's extension to change its format.

After replacing the fictional portraits with actual founder photos, remove the two <figcaption>Placeholder photo</figcaption> labels and update each img alt text to identify the actual founder.

## Official documentation

- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages
- https://support.squarespace.com/hc/en-us/articles/360002101888-Edit-your-domain-s-DNS-records
