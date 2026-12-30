# hermes-pages

Static pages published by the Hermes harness (validated, no secret values).

Live site: **https://utshab500.github.io/hermes-pages/**

## Pages

| Page | Link |
| --- | --- |
| Home Agent Stack — system diagram | https://utshab500.github.io/hermes-pages/home-agent-stack/ |
| Portfolio & résumé | https://utshab500.github.io/hermes-pages/utshab-saha-resume/ |
| Résumé — print view (HTML) | https://utshab500.github.io/hermes-pages/utshab-saha-resume/resume.html |
| Résumé — PDF | https://utshab500.github.io/hermes-pages/utshab-saha-resume/Utshab-Saha-Resume.pdf |

The repo root (`/hermes-pages/`) redirects to the portfolio page.

## Source layout

```
index.html                      root → meta-refresh redirect to utshab-saha-resume/
home-agent-stack/index.html     system diagram
utshab-saha-resume/index.html   portfolio landing page
utshab-saha-resume/resume.html  print resume (source of the PDF)
utshab-saha-resume/Utshab-Saha-Resume.pdf
```

## Publishing

Pages are validated and published with the `static-pages` skill:

```
validate_page.py <dir>          # structure, files, secrets → PAGE VALIDATION OK
publish_page.py --dir <dir> --message "pages: <what changed>"
```

After publishing, the live URL is re-fetched (cache-busted) until the new
content appears — GitHub Pages lags a few polls.
