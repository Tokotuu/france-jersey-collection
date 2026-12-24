# France jersey collection

My France (FFF) jersey collection: what I own, what I want, sizes, notes and my ranking.

**Website: https://tokotuu.github.io/france-jersey-collection/**

`index.html` is both the website and the data: it is the only file to edit.
Every change saved to GitHub is on the website a minute or so later.

## Update

On github.com, open `index.html`, click the pencil, make the change, then "Commit changes".

- **Status**: change the word after `card` to `owned`, `missing`, `wanted` or `returning`.
  The card colour follows.
- **Rank**: it is the order of the `<section>` blocks. Move a whole block up or down and the
  numbers follow. Match and Stadium versions of a jersey sit in one block and share its rank.
- **Size, code…**: edit the text directly.
- **Description**: one short optional line, only what the photos don't show, such as the
  tournament, then how it fits in `<b>bold</b>`.
  Details such as tag numbers go below it as a comment, `<!-- like this -->`: kept in the file,
  not shown on the page (but still public on GitHub).
- **Photos**: upload the file to `photos/`, copy an existing photo line in `index.html` and
  change the file name in both places. JPG, PNG or WebP all work. Capitals matter in file names.
- **New jersey**: copy a whole `<section>`, paste it at its rank and edit it, including the year in
  `--year` (used for sorting). The words after
  `card` are: status, `match` or `stadium`, `home`, `away` or `special`, `short` or `long`
  (sleeve). The filters use them.

To edit on the Mac instead: `git pull` first, edit, then commit and `git push`.

Every change is kept in the GitHub history, so an earlier version can be restored.

## Photo names

`year-kit-version-sleeve-number`, for example `2022-home-match-ss-3.jpg`.

- **kit**: `home`, `away`, `third` or `special`. A second one the same year gets a 2: `away2`.
- **version**: `match` or `stadium`. Left out when both versions share the photo: `2010-home-ss-1.jpg`.
- **sleeve**: `ss` (short) or `ls` (long).
- **number**: 1, 2, 3…

The names only keep the folder tidy: a photo shows on the page once it has a line in
`index.html`, and the order of the lines is the order on the page.

## Files

```
index.html    the website and the data
photos/       jersey photos
icon.png      browser tab and phone home-screen icon
README.md     this file
```
