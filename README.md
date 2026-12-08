# Recruitment Scrape

A single-page tracker for recruiting roles pulled from a list of company career sites each Monday. Roles are grouped by industry (Tech, Retail & consumer goods, Automotive, Apparel, Tennis, Entertainment) plus a UK page, and split into tiers: MBA 2027, Priority, Non-priority and Stretch.

Features:

- Summary view of every role by tier, with weekly run history
- Full role cards with location, work authorisation, pay, posting date and caveats
- Applied and Not interested ticks for each role
- Skipped log showing roles each run left out and why
- Company list with career-site status, plus suggested companies to add

## Note on data

This page was built as a Claude artifact. The role data and ticks live in the artifact's own data store (`window.claude`), so opening `index.html` on its own shows the empty "Roles are not available in this view" state. Hosting it elsewhere would need a different data source in `start()`.
