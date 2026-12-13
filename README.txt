# UGMS Website Starter

A responsive one-page website starter for United Gospel Missionary Society.

## Preview locally
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. For best results, use a simple local web server or deploy the folder to a static host.

## Included
- Responsive Home, About, Ministries, Tuition Centres, Prayer, Donate and Contact sections.
- UGMS logo and selected ministry photos extracted from the supplied UGMS prayer-request PDF.
- Contact enquiry uses `mailto:` and does not store submissions.
- Donation bank details and QR image are reproduced from supplied UGMS material.

## Important before publishing
- Confirm the bank details and test the QR code with a payment app.
- Confirm permission to publish all people/children photographs.
- Confirm current ministry descriptions, locations, student numbers, registration details and leadership names.
- Add a privacy policy and a secure server-side contact form if collecting personal information.
- Ask the organisation's bank/accountant about donation receipts, tax exemption and foreign contribution rules. No tax-benefit claim is made on this site.
- Connect the domain and hosting account controlled by UGMS.

## Editing
Open `index.html` in a code editor. Images are in the `assets/` folder.

## Content notes
Names, locations, tuition-centre counts and bank details are supplied by UGMS. Review time-sensitive counts and financial information with UGMS before each publication.

## Before sharing links
The social-share image in `index.html` (`og:image`) uses a relative path. Once the live domain is known, change it to the full address (for example https://your-domain/assets/logo.png) so WhatsApp and Facebook previews show it.

## Monthly update guide
Edit `index.html` in a text editor, then upload the changed files to the server.

1. Prayer date label: search for `Prayer update –` and change the month and year.
2. Prayer requests: search for `id="prayer"` and edit the `prayer-item` cards (one card per request).
3. Tuition centre numbers: search for `id="centres"` and edit the numbers in each `centre` card.
4. "At a glance" strip: search for `class="stats"`. The numbers are 4 tuition centres, 96 children (24 + 40 + 10 + 22), 9 mission fields and 6 states and territories. Update them whenever the centre numbers or mission fields change.
5. Staff, Governing Body and General Body names: search for `id="people"`.
6. Photos: put new files in `assets/gallery/images/<Place name>/` and add a matching `<figure>` in the gallery section. Keep image width to about 1200px. Give a replaced photo a new file name, because the server caches images.
7. After uploading, open the live site and check the page on a phone.

Extra steps when you change the page:
- In `sitemap.xml`, change the `lastmod` date to the day you updated the site.
- Gallery photos have a small copy in `assets/gallery/thumbs/` (same folder and file name, about 600px wide) used in the grid. When you add a photo, make a small copy there too and set `data-full` to the full-size path (copy an existing gallery photo's markup).
