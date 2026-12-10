# exzellentgruppe.com

Forwards every visit to https://exzellentgruppe.de, keeping the path, query and anchor
(for example exzellentgruppe.com/kontakt → exzellentgruppe.de/kontakt).

The real site lives in [EXZELLENT/exzellentgruppe](https://github.com/EXZELLENT/exzellentgruppe).
This repo exists only because a GitHub Pages site can serve a single custom domain.

- `index.html` and `404.html` are identical: GitHub Pages serves `404.html` for any unknown path,
  and its script sends the visitor to the same path on exzellentgruppe.de.
- `CNAME` sets the custom domain. HTTPS comes from GitHub Pages' free automatic certificate.

DNS for exzellentgruppe.com (registered at Hostinger):

| Type  | Name | Value                 |
|-------|------|-----------------------|
| A     | @    | 185.199.108.153       |
| A     | @    | 185.199.109.153       |
| A     | @    | 185.199.110.153       |
| A     | @    | 185.199.111.153       |
| CNAME | www  | exzellent.github.io   |
