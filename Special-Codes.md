There are a few special codes that you can use on the site, providing access to advanced features.

## `{{% imgfloatleft "filename" "title" %}}`

This code displays the image with the specified filename, up against the left margin with text flowing around it to the right.  The specified title is used for visually impaired visitors to the site.

## `{{% production %}}` ...text... `{{% /production %}}`
## `{{% sandbox %}}` ...text... `{{% /sandbox %}}`

These codes force the text inside of them to be displayed only on the production site, or only on the sandbox site, respectively.  This is useful when you want some sandbox text not to be published, even if someone publishes the sandbox site to production.  For example, before we're ready to start ticket sales, the ticket sales might be inside of a `{{% sandbox %}}` pair, so that we can test them on the sandbox site, and might have an adjacent `{{% production %}}` pair enclosing a message that tickets are not yet available.

## `{{% sponsor %}}` ...name... `{{% /sponsor %}}`

These tags display “Concert sponsor:“ or ”Event sponsor:” followed by the provided name, with the correct styling used for sponsor listings on our pages.  `sponsors`, plural, can also be used.  You would normally use it in an `index.md` file for a concert or event.

## `{{% ticketform product-ID %}}`

This tag displays a “Buy Tickets” button which launches a ticket order form for tickets with the specified product ID.  You would normally use it in a `seating*.md` file for a concert or event.

## `{{% venue code %}}`

This tag should only be used in a `confirms/*.md` file.  It inserts the name, address, and map link of the venue with the specified code.  Recognized codes are `fccpa` and `laumc`.

## `{{% youthnote %}}`

This tag displays a note that students 25 and under get free admission with student ID, using the styling that we prefer for that note.  You would normally use this on a concert or event page.

## Others

A few special codes are used in exactly one place, adding special functionality to a specific page.  You probably don't need to change them, but you might want to know what they are:

| Code | Feature |
| --- | --- |
`{{% concerttable %}}`     | Displays a two-column table with months and links to concerts
`{{% donationform %}}`     | Displays a donation form
`{{% emaillist %}}`        | Displays a form for joining our email list
`{{% eventtable %}}`       | Displays a two-column table with months and links to events
`{{% physmaillist %}}`     | Displays a form for joining our physical mail list
`{{% subscriptionform %}}` | Displays a form for purchasing season subscriptions
