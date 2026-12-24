# France jersey collection

My France (FFF) jersey collection: what I own, what I want, sizes, notes and my ranking.

**Website: https://tokotuu.github.io/france-jersey-collection/**

`index.html` is both the website and the data: it is the only file to edit.
Every change saved to GitHub is on the website a minute or so later.

## Update

On github.com, open `index.html`, click the pencil, make the change, then "Commit changes".

- **Status**: change the word after `card` to `owned`, `missing`, `wanted` or `returning`.
  The label and colour follow.
- **Rank**: it is the order of the `<section>` blocks. Move a whole block up or down and the
  numbers follow. Match and Stadium versions of a jersey sit in one block and share its rank.
- **Size, note, code…**: edit the text directly.
- **Photos**: upload the file to `photos/`, copy an existing photo line in `index.html` and
  change the file name in both places. JPG, PNG or WebP all work. Capitals matter in file names.
- **New jersey**: copy a whole `<section>`, paste it at its rank and edit it. The words after
  `card` are: status, `match` or `stadium`, `home`, `away` or `special`, `short` or `long`
  (sleeve). The filters use them.

To edit on the Mac instead: `git pull` first, edit, then commit and `git push`.

Every change is kept in the GitHub history, so an earlier version can be restored.

## Files

```
index.html    the website and the data
photos/       jersey photos
icon.png      browser tab and phone home-screen icon
README.md     this file
```
