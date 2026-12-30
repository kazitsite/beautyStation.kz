BEAUTY STATION.KZ — static online store
======================================

Files:
- index.html     main storefront
- style.css      responsive burgundy / ivory / gold design
- script.js      search, categories, product view, cart, language switch, WhatsApp checkout
- products.json  1,000 products imported from the supplied Excel workbook
- assets/music.mp3  add your own audio file here to enable background music

Run:
1. Upload all files and folders to one hosting directory (GitHub Pages works).
2. Keep products.json in the same directory as index.html.
3. Add your own music file as assets/music.mp3 (MP3).
4. Open the website via hosting or a local web server. Fetching products.json may not work when index.html is opened directly as file://.

Catalog notes:
- Product names, brands, prices, SKUs, stock fields and photo links come from the supplied workbook.
- Categories are assigned by simple keyword rules from product names so filtering works; review them if you need exact merchandising categories.
- Product prices are preserved as provided in the workbook.
- The photo URLs are kept as supplied. If a URL is a hosting-page URL rather than a direct image URL, replace it with a direct JPG/PNG/WebP link in products.json or the Excel sheet.
- No delivery/payment terms or store address were invented.
- Music is intentionally not auto-played. Add your own audio file before using the music toggle.
