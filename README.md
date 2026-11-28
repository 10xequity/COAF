# Colorado Athletics Foundation — coloradoaf.org

Static HTML/CSS/JS charity site built for Google Ad Grants compliance.
Deploy target: GitHub Pages + Cloudflare. Deploy, design and content notes: private repo `10xequity/coaf-hq`, folder `docs/COAF-site/`.

Structure: 12 HTML pages (shared header/footer pattern), css/styles.css,
js/main.js, sitemap.xml, robots.txt, CNAME, 404.html.
Pages are generated from build.py — edit page content there and re-run
`python3 build.py`, or edit the HTML directly (build.py then becomes stale).

Before launch: work through NEEDS-REAL-DATA.md in that private folder.
Content rules for site copy: see the private coaf-hq repo.
