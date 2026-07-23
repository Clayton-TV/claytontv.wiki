# Environments and Deployments

We run the new Clayton TV on **three environments**. Each one follows a branch
and updates itself whenever that branch changes — there's no manual deploy step
to remember.

## The three environments

**dev** — https://dev.claytontv.co.uk. Where work lands first. It moves fast and
can be broken at any moment, so treat it as a place to integrate changes, not
somewhere to show anyone.

**beta** — https://beta.claytontv.co.uk. The preview site. This is the one the
team and our congregation testers look at, so it should stay in a decent state.
See [The Beta Site](https://github.com/Clayton-TV/claytontv/wiki/The-Beta-Site)
for the plain-English version we point testers at.

**production** — the live site at https://claytontv.co.uk. The real thing, seen
by the public. Changes only reach here once they've been through dev and beta.

## How a change travels

Work flows one way, **dev → beta → production**:

1. Open a pull request into **dev**. Once it's merged, dev redeploys.
2. When the work on dev is solid, it's promoted to **beta** for the team and
   testers to try.
3. When beta is signed off, it's promoted to **main**, which is production.

Each promotion is just a merge into that branch. See
[Git Branches](https://github.com/Clayton-TV/claytontv/wiki/Git-Branches) for how
to get your work into dev in the first place.

## What a deploy actually does

Merging into `dev`, `beta` or `main` kicks off a GitHub Actions workflow that
builds the site, ships it to the server, runs database migrations, rebuilds the
search index and restarts the app — then checks the site returns a 200 before it
calls the deploy done. None of that is manual. You can watch it happen on the
repo's **Actions** tab, and if you ever need to, you can start a deploy by hand
from there too.

## Server detail

The nuts and bolts — server layout, services, secrets, the release procedure
itself — live in
[`docs/DEPLOYMENT.md`](https://github.com/Clayton-TV/claytontv/blob/beta/docs/DEPLOYMENT.md)
in the main repo. That's the source of truth for anything at the server level.
