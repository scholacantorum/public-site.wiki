❗️ This page describes tasks related to concert listings.  Tasks related to event listings are identical, except that they are in the `events` directory instead of the `concerts` directory.

## Task: Change the title of a concert

Edit the `title` [[metadata]] in the `/concerts/«concertname»/index.md` file.

## Task: Change the image for a concert.

Upload a new `image.png` or `image.jpg` to the `/concerts/«concertname»` directory.  It should be more or less square, and at least 300px on a side.  (600px is better; more than that is unnecessary but OK.)  Make sure you don’t have both `image.png` and `image.jpg`; use one or the other.

Then, in the `/concerts/«concertname»/index.md` file, change the `src` and `title` of the image in the `resources` metadata to match the new image.

## Task: Change the [[social media image|Social Media Images]] for a concert.

Upload a new `ogimg.png` to the `/concerts/«concertname»` directory.

## Task: Change the text for a concert that appears on the “Concerts” index page.

Edit the `/concerts/«concertname»/summary.md` file.

## Task: Change the text for a concert that appears on the specific concert page.

Edit the `/concerts/«concertname»/index.md` file.

Note the following [[special codes]] that are used in these files:

* `{{% sponsor %}} «name» {{% /sponsor %}}` displays `«name»` as the sponsor of the concert, with appropriate formatting.  (`sponsors`, plural, also works.)
* `{{% youthnote %}}` displays the usual note about students under 25 getting in free, with appropriate formatting.

## Task: Change the text of a concert that appears in Google search results, Facebook links, etc.

Edit the `description` and possibly `ogdesc` [[metadata]] in the `/concerts/«concertname»/index.md` file.

## Task: Change the date, time, or location of a concert seating.

Edit the `/concerts/«concertname»/seating*.md` file corresponding to the seating you want to change.

To change the date or time, edit the `datetime` [[metadata]] setting.  Its value must have the form `YYYY-MM-DD HH:MM:SS`, with the hours given on 24-hour clock.  If the time is not known, the `HH:MM:SS` can be omitted.

To change the location, edit the `venue` metadata setting.  Its value must be `fccpa`, `laumc`, `memchu`, or `mvcpa`.  If you need a different venue, ask the site maintainer to add it for you.

## Task: Change the ticket handling for a concert seating.

Edit the `/concerts/«concertname»/seating*.md` file corresponding to the seating you want to change, and change the part below the metadata.  You can put anything you want there, but common options are:

* A text message, like `Tickets are not yet available` or `Online sales have closed; tickets are available at the door`.
* A message with a link, like `Tickets are available from the [MVCPA box office](https://...)`.
* A `{{% ticketform «product-ID» %}}` tag.  This will show a “Buy Tickets” button, which opens an order form for a ticket purchase.  The `«product-ID»` specifies which ticket is being purchased; see [[Defining Products]] if you don’t have a product ID.

## Task: Add or remove a seating of a concert.

Add or remove a `/concerts/«concertname»/seating*.md` file.  At minimum, a newly added file must have a `datetime` [[metadata]] setting as described above.  It should probably have a `venue` setting and some ticket handling text, also as described above.

Every concert must have at least one seating.  The styling of the site assumes it will have no more than two.  If you add more than two seatings, it will work but it may not look right.  (This is one point of difference with events:  the styling of the site assumes that events have only one seating.)

## Task: Add a new concert

Copy the entire directory for an existing concert, creating a new directory with the name of the new concert.  Modify everything in it following the instructions above.  Also change the `weight` [[metadata]] in the `/concerts/«concertname»/index.md` file to specify where this concert should appear in the ordered list of concerts.

## Task: Remove a concert

Delete the entire `/concert/«concertname»` directory.
