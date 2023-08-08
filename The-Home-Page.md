The home page has a main article, a set of sidebar articles, and some
[[metadata]].

## Task: Change the text of the main article

Edit the file
[`home/index.md`](/scholacantorum/public-site/blob/master/home/index.md).

Note the [[metadata]] used in this file:

* `title: XXX` specifies the title and heading of the main article.

Note the special codes used in this file:

* `{{% concerttable %}} ... {{% /concerttable %}}` displays a two-column table
  with months and concert name links.  The text between the tags is displayed
  next to the table, either to the right or below depending on screen size.
* `{{% buy-tickets «product-name» «product-ID» %%}` displays a “Buy
  Subscriptions” button that opens a subscription purchase form.  «product-ID»
  specifies which subscription is being purchased.
* `{{% imgfloatleft «imgname» «imgtitle» %}}` displays the specified image, up
  against the left margin with text wrapping around it on the right.  The
  «imgname» needs to be defined in the home page metadata (see below).  It uses
  the specified title for visually impaired visitors to the site.

## Task: Add, change, or remove a sidebar article

Add, edit, or remove the corresponding `*.md` file in the
[`home`](/scholacantorum/public-site/blob/master/home) directory.  Each `*.md`
file there, other than `index.md`, corresponds to a sidebar article.

Note the [[metadata]] used in these files:

* `title: XXX` specifies the title and heading of the article.
* `weight: NNN` specifies the order in which the sidebar articles appear (lowest
  numbers first).

Note the special codes used in these files:

* `{{% eventtable %}}` displays a two-column table with months and event name
  links.  For each event, this table uses the short name of the event, if the
  event defines a `short` metadata setting; otherwise it uses the title of the
  event.

## Task: Change the [[social media image|Social Media Images]] for the home page

Upload a new `ogimg.png` into the
[`home`](/scholacantorum/public-site/blob/master/home) directory.

## Task: Add an image to one of the articles on the home page.

First, upload the image file into the
[`home`](/scholacantorum/public-site/blob/master/home) directory.

Second, add an entry to the `resources` metadata in the top-level
[`_index.md`](/scholacantorum/public-site/blob/master/_index.md) file, like
this:

```
- name: «basename»
  src: home/«basename»
```

This is necessary to tell the site to look in the `home` directory for the
image, when it would normally look in the root directory.

Finally, add an `{{% imgfloatleft «basename» «title» %}}` tag to the article
where you want the image to appear.

⚠️ It may seem tempting to put a raw HTML `<img>` tag into the article, but
please don’t.  Images in such tags don’t benefit from any caching, so they slow
down page loads.

# Task: Add an attachment to an article

First, upload the attachment file into the
[`home`](/scholacantorum/public-site/blob/master/home) directory.

Then, add a link to it from the article, using the syntax `[text of
link](/home/«filename»)`.  If you need to ensure that the attachment opens in a
new window, you'll need to use raw HTML: `<a href="/home/«filename»"
target="_blank" rel="noopener">text of link</a>`.
