# Arch4Health home page

The home page of the Architecture for Health (Arch4Health) initiative. It links to every workshop, course, recording, and paper in one place.

The site is plain HTML and CSS with no build step, so it can be served by GitHub Pages or copied as-is to any other web host.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | All of the page content |
| `assets/css/style.css` | Styles (brand colours are defined at the top) |
| `assets/img/` | Logo, favicon, sharing banner, and workshop photos |
| `.nojekyll` | Tells GitHub Pages to serve the files without processing them |
| `CNAME` | The custom domain GitHub Pages serves the site on |

## Preview locally

Open `index.html` in a browser, or run a local server from this folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Push this folder to the `main` branch.
2. In the repository on GitHub, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.

All links inside the site are relative, so the same files work unchanged on a mirror or a custom domain.

## Common updates

Each editable block in `index.html` is marked with an HTML comment in capital letters.

**Announce a new workshop.** Update the two places that describe the upcoming workshop: the `NEXT WORKSHOP CARD` in the hero and the `UPCOMING WORKSHOP` block in the Workshops section. The "Next call for talks" button in the Get involved section should point to the same workshop website.

**Call-for-talks deadlines.** Anything with a `data-until="..."` attribute hides itself automatically after that time. Set it to the deadline in UTC (23:59 AoE is 11:59 UTC on the following day).

**After a workshop has taken place.** Copy one `<li class="event">` block in the `PAST WORKSHOPS` list, put it at the top, and fill in the date, venue, topics, website, and recording link.

**Add a course semester.** Copy one card in `COURSE OFFERINGS` and update the links. Add the new playlist to the Lectures card in the Resources section.

**Blog post.** The Resources section contains a commented-out card for the SIGARCH blog post. Uncomment it and fill in the URL once the post is published.

**Domain.** The site is served at <https://www.arch4health.com>. The `CNAME` file tells GitHub Pages which domain to use, and the `og:url`, `og:image`, and `canonical` lines in the `<head>` of `index.html` contain the same domain. Update all of them if the domain ever changes.
