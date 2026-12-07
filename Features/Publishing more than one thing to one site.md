---
updated: 2026-12-06
tags:
  - feature
  - github
  - publishing
  - prototype
---

# Publishing more than one thing to one site

One GitHub Pages site can hold more than one folder of the vault: your notes
at the root and a design deck at `/deck/`, say. Each folder is **a site of
its own**, built exactly like the main one, at its own path.

Everything goes to the one repository and branch set under **GitHub**.

## More folders

Set **Scope** to **One folder** and the **More folders** list appears under
the folder field. **Add folder** adds a row:

| Field | Example | |
| --- | --- | --- |
| **Vault folder** | `design/deck` | Built like the main site. |
| **Site path** | `deck`, or blank for the root | Where it lands. |

The row's description shows the address it will have, or what is wrong
with it.

> [!note] Only with one folder
> With **Scope** set to **The whole vault** the list is not offered: the
> whole vault is published already. Rows you saved earlier are kept, and
> come back when the scope is a folder again.

## Each folder is a whole site

An added folder gets everything the main site has:

- its notes as pages, with their own **search**, **file tree** and **front
  page**
- the **prototypes** inside it, published as they are (see
  [[Publishing a built app]])
- the same theme, password and comment settings as the main site

Its front page is its own README, index or home note, or the generated
overview when it has none. The **Home note** setting is the main site's.

> [!note] What a row cannot do
> Two rows cannot go to the same site path, and no row can use the main
> site's own folder or path. The panel says so on the row while it is still
> cheap to fix.

## Publishing

**Publish** sends every site. Each one is built and checked first, so a
problem in any of them stops the publish before anything is committed. Then
each is committed into its own path, and the log ends with every site's
address.

The **upload button** on a row publishes that folder alone.

**Build preview** builds every site as well: the main one at the top of the
preview, and each added folder at its site path, so you can click between
them before publishing.

## Folders inside folders

An added folder may sit inside the main one: the main site `design`, and
`design/deck` added at `deck`. The deck is published once, at `/deck/`. The
main site leaves it out, and its notes that link to or embed the deck's
pages point at `/deck/`.

Links work in every direction: a note in any of the sites that links to a
note in another goes to where that one is published.

## The main site in a folder

**Site folder**, in the **GitHub** section, puts the main site in a folder
of the site instead of at the root. Leave it blank for the root, which is
how every site starts. The address is shown beneath the field.

Nothing about the build changes. Every link a page carries is relative
already, so a site built for the root works one folder down.

## How the sites keep out of each other's way

Every site writes a record of what it sent, `.vault-publisher-manifest.json`,
at the top of its own folder, and the record says which site it is.

- A site replaces only what is in **its own folder**.
- It leaves alone **every folder holding another site's record**, so the
  main site at the root never deletes `deck/`, and the deck never touches
  anything outside it.
- The commit is made on top of what the branch already holds, so a file
  nobody listed is kept rather than lost.

## Moving a site

Change a path and the next publish asks before it changes anything that is
not its own.

- **Files already in the way.** A site that finds files in its folder that
  it did not put there lists them and asks before replacing them. When their
  record says which site they came from, the question names it.
- **The main site's own files.** An added folder never replaces the main
  site's stylesheets, scripts and fonts, whatever the answer. Choose another
  site path.
- **The copy left behind.** A site that finds its own record in another
  folder of the branch, its copy from before the move, offers to remove it.
  It is **kept unless you say otherwise**, because someone may have that
  address. No publish touches it again after that.

## Files that belong to the root only

- **`CNAME`**, the custom domain, is written only by the site at the root,
  because GitHub reads it from there and nowhere else. A site in a folder
  says in its log that it left the domain out.
- **`.nojekyll`** only works at the root, so a site in a folder makes sure
  there is one there.
- **GitHub Pages** is turned on by a publish when it is off, but never
  pointed at another branch: that is a decision about the whole site, and the
  log says so instead.

## Passwords

The site password **locks every site**, each with its own lock. See
[[Locking a site behind a password]].

## A reader's state stays with each site

Which pages a reader has seen, which tree folders they opened and the reveal
setting are kept per site, so two sites on one address do not mix them up.
Theme, width, view and wrapping are the reader's own taste and are shared.

## Related

- [[Publishing to GitHub Pages]]: the repository, the branch and the domain
  all of this shares.
- [[Publishing a built app]]: the prototypes inside a published folder.
- [[Every setting]]: the Scope and GitHub sections.
