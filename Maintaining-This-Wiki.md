# Maintaining this wiki

How this wiki is published, and how to change it.

## The mirror

The wiki is a mirror of `docs/wiki/` in the repo. The
`.github/workflows/wiki.yml` workflow copies those
pages into the GitHub wiki on every push to main that
touches `docs/wiki/`, and on manual dispatch.

Never edit pages in the wiki editor on GitHub. The
next push overwrites them. To change a page, edit the
file in `docs/wiki/` and open a pull request.

## The sidebar and footer

`_Sidebar.md` is the navigation shown on every page, and
`_Footer.md` is the line at the bottom of every page. Neither one
has a Next link, and neither is part of the Next chain. When you
add a page, add it to the sidebar too.

## The Next chain

Every page ends with a `Next:` link, and the chain
visits every page exactly once, starting at Home and
returning to Home. The tests check this
(`tests/test_docs.py`): 19 pages, a closed chain, every
link resolving. If you add a page, add it to the chain
and to [Contents](Contents), and keep the count at 19
in the test if the count changes.

## The first publish

The wiki's git repository does not exist until the
first page is created in the Wiki tab on GitHub. If the
publish workflow fails to clone the wiki, create any
first page in the Wiki tab and re-run the workflow.

## The workflow permission

The repo's default workflow permissions are read-only,
so `wiki.yml` carries its own top-level grant:

```yaml
permissions:
  contents: write
```

Without it the clone works and the push is denied 403.
Do not remove it.

Next: [Home](Home)
