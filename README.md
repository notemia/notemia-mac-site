# Notemia for Mac — site

Static site for [notemia-mac.app](https://notemia-mac.app): privacy policy and support in six
languages (en at the root; de, fr, es, pt-br, ru in folders).

**Publish:** GitHub Pages from `main`, root; `CNAME` holds the domain.

**Edit:** don't edit the HTML by hand. The text lives in the crm repo, `docs/legal/site/<lang>.json`
(with native and legal review notes); rebuild with
`python3 docs/legal/site/build.py ~/Documents/git/apps/notemia-mac-site`.
