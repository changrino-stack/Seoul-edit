# Seoul Edit

English-language editorial blog about Korean products and everyday culture, built from
Korean-language review and price data. Static HTML and one CSS file — no framework, no build
step, no external requests.

    index.html                                              home + post card
    posts/best-korean-sunscreens-amazon-2026.html           article no. 1
    about.html, disclosure.html                             site pages
    assets/style.css, assets/favicon.svg                    styles and icon
    assets/best-korean-sunscreens-2026-pin.png               social/Pinterest image (og:image, 1024×1536)
    assets/best-korean-sunscreens-2026-pin.jpg               same image, 96 KB, used on the pages
    robots.txt, sitemap.xml                                 search-engine basics

## Editing an article

All Amazon product links use `https://www.amazon.com/dp/{ASIN}`. Before the site is promoted
publicly, append the Associates tracking parameter to each one, e.g.
`https://www.amazon.com/dp/B0G616CQHX?tag=yourtag-20` (five links in the article, plus the
same five in its "Where to buy" list).

## Cache note

`style.css` is linked with a `?v=3` query. When you edit the stylesheet, bump that number in
the four HTML files so returning visitors load the new CSS.
