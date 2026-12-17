# judaicalink-redirect

Sends `judaicalink.org` and `www.judaicalink.org` to <https://web.judaicalink.org/>, path included, from GitHub Pages
(`index.html` for the start page, `404.html` for every other path). Normally bart does this; this repository takes
over while the DNS of `judaicalink.org` points to GitHub (A records 185.199.108.153–185.199.111.153, `www` as CNAME
`judaicalink.github.io`), e.g. while the university network is closed.
