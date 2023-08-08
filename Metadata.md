Most `*.md` files start with a “metadata” section which looks like this:

```
---
name: value
name: value
---
```

This section provides information about the page that is needed by the site
generator.  Some metadata settings can occur in any `*.md` file; others are only
recognized in specific files.  The recognized metadata settings are:

## `title: XXX`

This sets the title of the page, as it appears in the browser tab and in search
results.  Every page should have a title.

## `short: XXX`

This is a shorter version of the title used in the event table on the home page.
It is only recognized in concert and event pages.  It can be omitted if the
regular title is short enough.

## `description: XXX`

This is a one-paragraph description of the page.  It gets shown in search
results and social media links.  Every page should have a description.  If the
description is too long to fit on one line (which it usually is), you can write
it like this instead:

```
description: >
  First line of text.
  Second line of text.
```

## `ogdesc: XXX`

When someone links to one of our pages, social media will display the first line
or so of the description.  When you want it to display something different, you
can provide this metadata setting.

## `weight: 123`

When there are multiple sections of a page (e.g. articles on the home page) or
multiple pages in an index (e.g. concerts on the “Concerts” page), this dictates
the order in which they appear.  Lower numbers come first.

## `datetime: YYYY-MM-DD HH:MM:SS`

This setting is required in `seating*.md` files, and not useful anywhere else.
It specifies the exact date and time of the seating.  It must be specified in
exactly the format shown, using a 24-hour clock, and local (Pacific) time.  (It
is possible to leave out the entire `HH:MM:SS` part if the event is an all-day
event that doesn’t have a specific time.)

## `venue: XXX`

This setting is meaningful only in `seating*.md` files; it specifies the
location of the seating.  It can be omitted if the location is TBD.  The value
of this setting must be one of the known venue codes, such as `fccpa`, `laumc`,
`memchu`, or `mvcpa`.  The site will automatically expand this to the full name,
address, and Google Maps link for the venue.  If you need any other venue, ask
the site maintainer to add it for you.

## `menu`

Many pages will have

```
menu:
  main:
    weight: 10
```

or

```
menu:
  dropdown:
    weight: 40
    title: XXX
```

These settings cause the page to be listed in the site menu, either the main
menu or the dropdown menu.  The weight specifies the order of items in the menu.
The title, if provided, gives the page a different title in the menu than it has
elsewhere (usually a shorter one).  Note:  if you change what's in the main
menu, you will almost certainly have to change some of the site styles as well.
Changing the dropdown menu is no problem.

## `resources`

If your page embeds images, you probably want to add

```
resources:
- src: imagefilename.png
  title: Title of Image
```

to your metadata.  You can repeat the `src` and `title` lines if you have more
than one image.  This setting provides a title for the image, which is helpful
for disabled people who are listening to the site rather than seeing it.
