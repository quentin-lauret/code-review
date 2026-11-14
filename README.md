# Duck Review – legal pages

Static pages for the Duck Review iOS app, served by GitHub Pages.

- `privacy/index.html`: Privacy Policy (App Store guideline 5.1.1).
- `support/index.html`: Support page (Support URL in App Store Connect).

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000/privacy/
```

## Publish

GitHub Pages, branch `main`, folder `/` (root). Free Pages requires the repo to be public.
URLs: https://quentin-lauret.github.io/code-review/privacy/ and https://quentin-lauret.github.io/code-review/support/

Use them in App Store Connect (Privacy Policy URL, Support URL) and in the app (`MockData.privacyURL` in rubber-duck).
