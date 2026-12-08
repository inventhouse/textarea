# Maintaining this mirror

This is a self-hosted mirror of [antonmedv/textarea](https://github.com/antonmedv/textarea), served by GitHub Pages at <https://inventhouse.github.io/textarea/>.

## Branches

| Branch | Purpose |
|---|---|
| `master` | Exact mirror of upstream `master`. Never commit here; only fast-forward. |
| `bjh/develop` | Local modifications, kept as commits on top of `master`. |
| `bjh/release` | What Pages deploys. Point it at `bjh/develop` to release. |

## Modifications

- **Relative paths** for the favicon, the service worker's cached page, and the manifest's `start_url`, so the app works from the `/textarea/` subpath instead of only from a domain root.
- **`noopener,noreferrer`** on links opened from a note, so a linked page can't navigate the editor tab.
- **Content-Security-Policy** `<meta>` tag allowing images only from this site, so a crafted link's `style` can't load a remote `url()` to track who opens it.
- **Title detection** works when the leading `# Heading` is the only line, instead of waiting for a newline after it.
- **This file**, plus the note linking to it at the top of `README.md`.

## Service worker cache

The service worker serves its cached copy of the page before checking the network, and browsers only fetch a new copy when `sw.js` changes. Any change to `index.html` must also change `CACHE_NAME` in `sw.js`, or returning visitors keep the old page.

## Refreshing from upstream

```sh
git remote add upstream https://github.com/antonmedv/textarea.git  # once
git fetch upstream
git checkout master && git merge --ff-only upstream/master && git push origin master
git checkout bjh/develop && git rebase master
git push --force-with-lease origin bjh/develop
```

Upstream changes `CACHE_NAME` on most releases, so that line is the usual rebase conflict. Resolve it by setting a new name that differs from both sides. The note at the top of `README.md` may also conflict if upstream edits the heading; keep it directly after the heading.

## Releasing

```sh
git push --force-with-lease origin bjh/develop:bjh/release
```

Pages redeploys in about a minute. Force-refresh, or reload twice, to get past the service worker cache.
