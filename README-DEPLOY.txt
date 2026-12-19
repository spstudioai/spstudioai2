SP STUDIO ARCHITECTS AND INTERIORS — V2.0
GitHub Pages deployment package | Business Dreams

IMPORTANT: STAGING BUILD
This ZIP is for https://spstudioai.github.io/spstudioai/ first. All 43 HTML files preserve
existing V1 paths and relative assets. The 32 intended search pages have noindex,follow
during staging; official canonical and XML sitemap point to https://www.spstudioai.in.
This is intentional to avoid duplicate indexation while the current official site is live.
Do not submit the staging sitemap or change DNS until the final migration is approved.

UPGRADE EXISTING GITHUB REPOSITORY
1. Keep a backup of the current repository. Extract this ZIP; do not upload the ZIP itself.
2. Copy the CONTENTS of the extracted folder into the ROOT of the existing repository.
   Overwrite existing index.html and all matching files/folders. Do not rename assets.
   Keep .nojekyll. Never upload the enclosing ZIP folder, source backup or proofs.
3. Recommended: GitHub Desktop > clone existing repository > copy extracted files >
   commit all changes > push origin. This avoids the GitHub web uploader's file count limit.
   Browser upload: upload in batches below 100 files, preserving exact folder names.
4. Settings > Pages: main branch, / (root). Wait for successful deployment.
5. Review https://spstudioai.github.io/spstudioai/ on desktop and phone. Test all CTAs,
   galleries, filters, list/grid view, dropdown, contact form and page transitions.

IMPORTANT FORM / GOOGLE SETUP
The form validates phone format and prepares a WhatsApp enquiry. It does not store leads
on a server, send email automatically, or guarantee that the user sends the message.
Check contact details and test the actual inboxes and WhatsApp number with the client.
GA4 event hooks remain ready, but no real GA4 measurement ID or consent configuration
has been added. GSC verification has not been performed. Core Web Vitals are not certified.

PRODUCTION CUTOVER
After V2.0 approval, generate the production version with indexable robots meta and
self-referencing canonical URLs on the official domain. Validate sitemap, schema and old
URL mappings. No CNAME was provided; do not change MX/TXT (Zoho email) records.
Existing compatibility pages use HTML redirects, not HTTP 301s.
Do not remove robots noindex until the official domain is correctly connected.

MEDIA / COPYRIGHT
All project pictures are supplied studio material, optimized WebP variants with existing
image metadata. Both logo files are the exact bytes of the newly supplied original files.
No third-party stock images have been passed off as client projects. Sketch graphics
are original conceptual illustrations; they are not actual property plans or approvals.
Client-provided image quality limits resolution; upscaling does not create real 4K detail.
Image drag/right-click and text-selection deterrents are not DRM and the browser code
can always be accessed. Standard browser functionality and input/contact copying remain
available. Avoid publishing master photos, confidential drawings or editable private source.

QA
Static validation: 43 HTML files, 32 sitemap URLs, 100 WebP image files.
No broken relative link/asset, JSON-LD parsing or image dimension/alt errors found.
Headless Chromium unavailable in the build environment. Actual interactive browser
testing and genuine Core Web Vitals measurement remain pending on the deployed site.

Design: original signature architectural editorial direction — ivory, steel blue, midnight,
amber and carbon. Lightweight CSS, SVG and vanilla JavaScript. Reduced-motion support.
Prepared by Business Dreams | info@businessdreams.in
