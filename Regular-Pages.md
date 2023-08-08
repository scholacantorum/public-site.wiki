This page covers all “regular” pages of the site, that is, all pages except the
[[home page|The Home Page]], the [[concert and event indexes and pages|Concerts
and Events]], and the [[“About Schola Cantorum” and “Our Leadership”
pages|Structured Pages]].

Each regular page has its own directory, generally with the same name as the
page.

## Task: Change the title of a page, as it appears on the page, in the browser title bar, in Google search results, in Facebook links, etc.

Edit the `title` [[metadata]] in the `«pagedir»/index.md` file.

## Task: Change the title of a page as it appears in the menu.

Edit (or add) the `title` setting in the `menu` metadata in the
`«pagedir»/index.md` file.

## Task: Change the [[social media image|Social Media Images]] of the page

Upload a new `ogimg.png` to the `«pagedir»` directory.

## Task: Change the text of the page, as it appears in Google search result, Facebook links, etc.

Edit the `description` and possibly `ogdesc` metadata in the
`«pagedir»/index.md` file.

## Task: Change the text of the page, as it appears on the page

Edit the text in the `«pagedir»/index.md` file.

## Task: Add an image to the page

First, upload the image file into the `«pagedir»` directory.

Then, add an `{{% imgfloatleft «filename» «title» %}}` tag to the article where
you want the image to appear.

⚠️ It may seem tempting to put a raw HTML `<img>` tag into the article, but
please don’t.  Images in such tags don’t benefit from any caching, so they slow
down page loads.

# Task: Add an attachment to an article

First, upload the attachment file into the `«pagedir»` directory.

Then, add a link to it from the article, using the syntax `[text of
link](«filename»)`.  If you need to ensure that the attachment opens in a new
window, you'll need to use raw HTML: `<a href="«filename»" target="_blank"
rel="noopener">text of link</a>`.
