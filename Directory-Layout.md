## Directory Layout

| File | Contents |
| ---- | ---------|
`_index.md`            | [[Metadata]] for the home page
`ogimg.png`            | [[Social media image\|Social Media Images]] for the home page
`schola-55.pdf`        | Season brochure (which is linked from the home page)
`about`                | “About Schola Cantorum” page
`   index.md`          | Introductory text and [[metadata]] for the page
`   intro`             | Introduction section of the page
`      image.jpg`      | Image for the introduction section
`      index.md`       | Text for the introduction section
`   history`           | History section of the page
`      image.jpg`      | Image for history section
`      index.md`       | Text for history section
`asset-archive`        | Archive of original image files
`concerts`             | “Concerts” page
`   _index.md`         | Text and [[metadata]] for the page
`   ogimg.png`         | [[Social media image\|Social Media Images]] for the page
`   «concert-name»`    | Page for an individual concert
`      index.md`       | Text and [[metadata]] for the page
`      image.jpg`      | Image for the concert
`      ogimg.png`      | [[Social media image\|Social Media Images]] for the concert
`      seating1.md`    | Ticket sales text and [[metadata]] for the first seating
`      seating2.md`    | Ticket sales text and [[metadata]] for the second seating, if any
`      summary.md`     | Text about the concert to put on the “Concerts” page
`confirms`             | Text for order confirmation emails
`   _index.md`         | [[Metadata]] for this section
`   «product-id».md`   | Paragraph for orders including this product
`donations`            | “Donate” page
`   index.md`          | Text and [[metadata]] for the page
`events`               | “Events” page
`_index.md`            | Text and [[metadata]] for the page
`   «event-name»`      | Page for an individual event
`      index.md`       | Text and [[metadata]] for the page
`      image.png`      | Image for the event
`      ogimg.png`      | [[Social media image\|Social Media Images]] for the event
`      seating.md`     | Ticket sales and [[metadata]] for the event
`      summary.md`     | Text about the event to put on the “Events” page
`home`                 | Content for the home page
`   index.md`          | Main section text for the home page
`   events.md`         | Sidebar article for the home page
`   greg.296.jpg`      | Image used by home page
`   sing.md`           | Sidebar article for the home page
`leadership`           | “Leadership” page
`   «position»`        | Section of the page for a particular position
`      index.md`       | Text and [[metadata]] for the position
`      image.jpg`      | Image for the position
`mailing-list`         | “Mailing Lists” page
`   index.md`          | Text and [[metadata] for the page
`outreach`             | “Educational Outreach“ page
`   index.md`          | Text and [[metadata]] for the page
`   outreach.png`      | Image used on the page
`policies`             | “Web Site Policies” page
`   index.md`          | Text and [[metadata]] for the page
`press`                | “Press Releases” page
`   index.md`          | Text and [[metadata]] for the page
`   «date».pdf`        | Press release from the specified date
`sing`                 | “Sing” page
`   index.md`          | Text and [[metadata]] for the page
`   audition.pdf`      | PDF attachment linked from the page
`   audition-solo.pdf` | PDF attachment linked from the page
`volunteering`         | “Volunteer Opportunities” page
`   index.md`          | Text and [[metadata]] for the page

## Home Page

The home page comprises a main article and a set of sidebar articles.  `home/index.md` is the main article.  Any other `home/*.md` files are rendered as sidebar articles, in the order specified by the `weight` setting in their [[metadata]].

## Concerts and Events

The `concerts` and `events` directories have a subdirectory for each concert or event to be displayed.  Each concert or event subdirectory needs, at minimum:
  * An `index.md` file, with text for the concert/event page, and [[metadata]] for the concert/event
  * An `image.png` or `image.jpg` file, with an image for the concert/event.  It should be square in shape and at least 300px on a side; 600px is better; more than that is unnecessary but not harmful.
  * One or more `seating*.md` files, with [[metadata]] describing the date, time, and place of the seating, and text describing how to purchase tickets for it.  This could be “Tickets aren’t available yet”, or a link to another site, or a [[special code|Special Codes]] for ticket purchase on our own site.  Note that the styling of the site assumes a maximum of two seatings per concert and one per event; if there are more, they will be presented but the styling may need adjustment.
  * A `summary.md` file, with summary text about the concert/event to display on the “Concerts” or “Events” index page.

A concert or event subdirectory may also contain a [[social media image|Social Media Images]] file (`ovimg.png`), and any other assets used by the page.

The top-level `concerts` and `events` directories can have an `_index.md` file, with text to be displayed underneath the concert or event listing on the index page; a [[social media image|Social Media Images]] file (`ovimg.png`) for the index page; and any other assets used by the index page.

## About and Leadership Pages

The “About Schola Cantorum” and “Our Leadership” pages have special styling that renders different sections of the page in different places depending on browser width.  For that reason, their directories are broken up into subdirectories containing each section.  The “About Schola Cantorum” page has two sections: an introduction and a history section.  The “Our Leadership” page has four sections, one each for Music Director, Assistant Conductor, Executive Director, and Board of Directors.

## All Other Pages

All other pages have a single-level directory for the page, containing an `index.md` with text and [[metadata]], plus any additional assets needed by the page.
