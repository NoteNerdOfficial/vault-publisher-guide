---
updated: 2026-12-06
tags:
  - feature
  - github
  - publishing
  - prototype
---

# Publishing more than one thing to one site

One GitHub Pages site can hold more than the vault: the vault at the root
and a prototype at `/checkout/`, or the vault in `/notes/` and an app on the
front page. Each one is **published on its own**, so updating the
prototype's link does not rebuild the vault, and publishing the vault leaves
the prototype alone.

Everything goes to the one repository and branch set under **GitHub**. Both
settings below are in that section too.

## The vault in a folder

**Site folder** puts the vault in a folder of the site instead of at the
root. Leave it blank for the root, which is how every site starts. The
address the vault will have is shown beneath the field.

Nothing about the build changes. Every link a page carries is relative
already, so a site built for the root works one folder down.

## Extra publishes

A list of vault folders, each sent as it is to a folder of the site.

| Field | Example | |
| --- | --- | --- |
| **Name** | `Checkout` | What its command and the publish log call it. |
| **Vault folder** | `proto/checkout/dist` | Sent whole, byte for byte. |
| **Site folder** | `checkout`, or blank for the root | Where it lands. |

Each row gets its own command, **Publish Checkout (extra publish)**, and an
upload button beside it in settings. The row's description shows the
address it will have, or what is wrong with it.

Nothing is rendered. The folder goes out through the same rules as
**Publish folders whole** (see [[Publishing a built app]]): excluded folders,
hidden paths, `node_modules` and the size limit still apply, and `.md`,
`.canvas` and `.base` files are never sent as source.

> [!note] What a row cannot do
> Two rows cannot go to the same site folder, or send the same vault folder
> (or one inside the other). Neither can go where the main site is. The
> panel says so on the row while it is still cheap to fix.

## A folder given to an extra publish leaves the main site

The vault's own build leaves that folder out, whatever the scope is. A note
that links to a page in it, or embeds it, is pointed at the extra publish's
address instead. The build report lists each one under **Published
separately**.

If the extra publish has never been published, the publish log says those
links lead nowhere yet. Publish it, and they work.

## How the publishes keep out of each other's way

Every publish writes a record of what it sent,
`.vault-publisher-manifest.json`, at the top of its own folder, and the
record says which publish wrote it.

- A publish replaces only what is in **its own folder**.
- It leaves alone **every folder holding another publish's record**, so the
  main site at the root never deletes `checkout/`, and the `checkout` publish
  never touches anything outside it.
- The commit is made on top of what the branch already holds, so a file
  nobody listed is kept rather than lost.

## Moving a publish

Change a site folder and the next publish asks before it changes anything
that is not its own.

- **Files already in the way.** A publish that finds files in its folder
  that it did not put there (a prototype moved to the address the main site
  used to serve it from, say) lists them and asks before replacing them. When
  their record says which publish they came from, the question names it.
- **The main site's own files.** An extra publish never replaces the main
  site's stylesheets, scripts and fonts, whatever the answer. Choose another
  site folder.
- **The copy left behind.** A publish that finds its own record in another
  folder of the branch, its copy from before the move, offers to remove it.
  It is **kept unless you say otherwise**, because someone may have that
  address. No publish touches it again after that.

> [!tip] Keeping an address that is already out there
> To turn a prototype the main site has been publishing into an extra
> publish without breaking its link, give it the same site folder it has now.
> The first publish asks to replace the main site's old copy; say yes.

## Files that belong to the root only

- **`CNAME`**, the custom domain, is written only by a publish at the root,
  because GitHub reads it from there and nowhere else. A publish in a folder
  says in its log that it left the domain out.
- **`.nojekyll`** only works at the root, so a publish in a folder makes sure
  there is one there.
- **GitHub Pages** is turned on by a publish when it is off, but never
  pointed at another branch: that is a decision about the whole site, and the
  log says so instead.

## Passwords

A password locks the **main site only**. Extra publishes go out in the clear,
and the settings say so when a password is set.

A locked site at the root still serves an unlocked folder beneath it
normally: its service worker covers that folder, but passes its files
through unchanged. See [[Locking a site behind a password]].

## A reader's state stays with each site

Which pages a reader has seen, which tree folders they opened and the reveal
setting are kept per site, so a main site and a site in a folder of it, on
one address, do not mix them up. Theme, width, view and wrapping are the
reader's own taste and are shared.

## Related

- [[Publishing to GitHub Pages]]: the repository, the branch and the domain
  all of this shares.
- [[Publishing a built app]]: publishing a prototype as part of the vault
  instead, and the rules an extra publish reuses.
- [[Commands and automation]]: each extra publish's command.
- [[Every setting]]: the GitHub section.
