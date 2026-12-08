# Recruitment Scrape

Live demo: https://cmoneysniper.github.io/recruitment-scrape/

A single-page tracker for recruiting roles pulled from a list of company career sites each Monday. Roles are grouped by industry (Tech, Retail & consumer goods, Automotive, Apparel, Tennis, Entertainment) plus a UK page, and split into tiers: MBA 2027, Priority, Non-priority and Stretch.

Features:

- Summary view of every role by tier, with weekly run history
- Full role cards with location, work authorisation, pay, posting date and caveats
- Applied and Not interested ticks for each role
- Skipped log showing roles each run left out and why
- Company list with career-site status, plus suggested companies to add

## Note on data

This page was built as a Claude artifact. Inside Claude, the role data and ticks come from the artifact's own data store (`window.claude`). When the page is opened anywhere else, such as the GitHub Pages demo, it loads a small set of fictional sample roles instead (see `SAMPLE` in `index.html`), and ticks are not saved.
