---
updated: 2026-11-30
tags:
  - feature
  - edit
  - prototype
  - slides
---

# Building a slide deck for Edit mode

Edit mode works on any HTML slide deck. It finds the deck by how it behaves,
not by a naming scheme, and it finds your components from the page's own
markup. Nothing on this page is required.

What follows is an optional convention: a handful of attributes that make
**Insert** better on a deck. If you write the generator that builds your
decks, or build them by hand, aim for this shape and every part of Insert
lights up.

## What Edit mode finds on its own

- **The deck.** A run of sibling elements with the same tag, where one is
  shown and the rest are hidden, is a deck. It gets **Add slide**, **Delete
  slide** and a **Slides** group in Insert. Turning slides with your own
  script, with classes like `active` or `is-current`, with `hidden`, or with
  an inline `display:none`, all work.
- **Components and text styles.** Anything interactive, anything with a
  component-like class (`card`, `tile`, `badge`, `btn` and so on), and any
  layer that holds others and appears more than once. Hidden ones count
  too: a component on a slide that isn't on screen, or on a hidden shelf, is
  listed and previewed at its real size.
- **Layouts.** Without a slide library, the deck's own slides are the
  layouts, one entry per shape ("Heading + List").

## The attributes, and what each one gives you

| Attribute | Put it on | What it gives you |
|---|---|---|
| `data-slide-library` | a hidden element holding one example of each layout | **Slides** offers those layouts first. The library is never counted as a slide and its examples are never taken apart into components. |
| `data-layout` | each slide, and each layout in the library | Layouts named by your label ("KPI dashboard"), and every slide with the same label counted as one layout. Also read: `data-template`, `data-slide-layout`. |
| `data-tpl-group` | each layout in the library | **Slides** split into a heading per group, such as "Slides · Strategy". Also read: `data-group`, `data-chapter`, `data-section`. |
| `data-density` | each layout in the library | A small tag on the row (`standard`, `dense`, `packed`, or whatever you use). Also read: `data-tpl-density`. |
| `data-shelf` | a hidden element holding your components | The stage says "Component shelf" for anything from it. Also read: `data-component-shelf`. |

Where an element has more than one of the names for the same thing, the
first in each list wins. Search in Insert matches layout names, group
names and density tags.

## A complete example

```html
<main class="deck">
  <!-- The component shelf: a div, not a section, so it is never a slide. -->
  <div class="slide" data-shelf style="display:none">
    <article class="shelf-item"><div class="stat-tile"><b>81%</b><span>Goal set</span></div></article>
    <article class="shelf-item"><div class="info-card"><h3>Title</h3><p>Body</p></div></article>
    <article class="shelf-item"><span class="status-badge">On track</span></article>
  </div>

  <!-- The slides: one shown, the rest hidden. -->
  <section class="slide is-current" data-layout="KPI dashboard" style="display:grid">
    <header><h1>Every measure beat target</h1></header>
    <div class="slide-body"><div class="stat-tile"><b>18%</b><span>Lift</span></div></div>
    <footer>Source: pilot data</footer>
  </section>
  <section class="slide" data-layout="Agenda" style="display:none">…</section>

  <!-- The slide library: one example per layout. -->
  <div class="template-library" data-slide-library style="display:none">
    <section class="slide" data-layout="KPI dashboard" data-tpl-group="Results" data-density="standard">…</section>
    <section class="slide" data-layout="Decision memo" data-tpl-group="Strategy" data-density="dense">…</section>
  </div>
</main>
```

Three things about where things sit:

- **Keep the shelf and the library a different tag from the slides**, or
  mark them as above. A `div` among `section` slides is never mistaken for a
  slide. The library is skipped wherever it sits, because of its attribute.
- **Put the library inside the deck's container** if your stylesheet scopes
  slide rules to it (`.deck .slide`). Its examples are styled by the page's
  own CSS, so they only look right where those rules reach.
- **Give every library layout a `data-layout`** that matches the label your
  slides use. A slide labelled "KPI dashboard" then counts as one of that
  layout, and the stage can list the slides it is on.

## How Insert shows a long deck

- **Groups fold.** On a page with more than 60 things to insert, every group
  starts closed except the one holding what Insert opened on. The headings
  and their counts read as a table of contents. A group you open or close
  stays that way. A search shows every match, folded or not.
- **The stage shows one thing large**, at **Fit** or **100%**, on a ground
  its words can be seen on: what it sits on in the page, unless that would
  hide white words on white. **Auto**, **Light** and **Dark** let you
  choose.
- **Under the stage, a line of facts:** where it comes from (the shelf, the
  library with its group and density, or hidden on the page), the slides
  it is on (click a number to turn the deck there), its size, its other
  looks (click one to show it), and the words it holds.

## How Replace keeps a slide's words

**Replace slide** gives the slide on screen another layout and keeps every
word on it. The slide keeps its own tag, id and place in the deck; its
layout class, its label and its contents change. On a deck built of
regions, the words go where you would put them by hand:

- **Same region first.** A heading in the slide's `<header>` goes to the
  layout's header, the `<footer>`'s source line to its footer, the
  `<aside>`'s note to its aside. Footer and aside words never move into the
  body, and body words never move into them.
- **Same kind of thing.** A tile goes into a tile of the same class, a badge
  replaces the layout's badge. A tile is a place only for a tile, so a
  paragraph is never poured into one.
- **Then any place for words.** Headings, paragraphs and quotes go to the
  next free place of their kind, then to any free place for words.
- **Nothing is lost.** What has no place is kept in the slide's body, after
  the layout's last part there, never after the footer. A card none of
  whose words found a place is kept as the card, whole.
- **Prompts stay.** A place the slide had nothing for keeps the layout's
  own words, as a prompt to type over.

To get the most from it, use the same class names for the same kind of
thing in every layout (`stat-tile` is always a stat tile), and keep a
footer's or aside's words as plain words or inline marks, or in a classed
element of their own.

## Related

- [[Editing a prototype]]: everything else Edit mode does.
- [[Publishing a built app]]: publishing HTML as-is, which Edit mode needs.
