# chemistrycommunities.org

The website of the Chemistry Community of Communities, served by GitHub Pages
from this repository at <https://chemistrycommunities.org>.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The About page, including the 150-word description and the organizers |
| `communities.html` | The list of participating communities, with subject-area filters |
| `publications.html` | Publications; currently placeholders |
| `style.css` | All styling for all three pages |
| `CNAME` | Tells GitHub the site answers at chemistrycommunities.org. Do not delete. |

## How to change the text

1. Click the file you want to change (for example `index.html`).
2. Click the pencil icon, top right.
3. Edit the text **between** the tags. In this line

   ```html
   <p>Any self-organized group supporting chemistry teaching or learning is welcome.</p>
   ```

   only the words between `<p>` and `</p>` are text on the page. Leave the angle-bracket
   parts alone.
4. Scroll down, click **Commit changes**, and click **Commit changes** again in the dialog.
5. The live site updates within a minute or two. Refresh the page to see it.

If something looks broken after an edit, open the file's **History** tab, find the version
before your edit, and copy the text back. Nothing is ever lost.

## How to add a community

In `communities.html`, find the list of `<li class="community">` blocks. Copy one whole
block, paste it in alphabetical position, and edit the four pieces: the link and short
name, the full name, the description, and the tags.

The `data-areas` attribute on the opening `<li>` is what makes the filters work. Use the
same words as the `data-area` values on the filter buttons higher up the page, separated by
spaces. For example:

```html
<li class="community" data-areas="computational visualization">
```

If a community belongs to a subject area that has no filter button yet, add a button in the
`.filters__buttons` block at the top of the page, following the pattern of the ones there.

## How to add a publication

In `publications.html`, each section has a commented-out pattern showing the markup to copy.
Replace the grey `<div class="placeholder">` block with a `<ul class="pubs">` list.

## Changing the colours

Open `style.css`. Everything is set in the `:root` block at the top. Changing `--accent`
changes the link and accent colour across all three pages at once.

## Notes

- Placeholders left deliberately: the organizers list in `index.html` has a bracketed
  placeholder for Barbara Reisner's department and institution, and all three publications
  sections are placeholders.
- Two community links point somewhere other than a website: CABL is an email address and
  IONiC is a Discord invite. Discord invites can expire, so that one is worth checking
  periodically.
- Logos are not used yet. When logo files arrive, add them to an `images/` folder in this
  repository and they can be placed in the community entries.
