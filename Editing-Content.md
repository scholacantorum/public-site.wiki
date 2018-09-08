If you want to change a page on the site, navigate through the [[directory layout]]
to the file containing the content for that page.  Just above the page content,
you’ll see a bar with a light gray background.  On the right side of that bar
are “Raw”, “Blame”, and “History” buttons.  To the right of those buttons is a
pencil icon.  Click on the pencil icon to edit the page.

While editing the page, you can click on the “Preview changes” tab to see what
your changes look like after formatting.  Click on the “Edit file” tab to
continue making changes.  Switch back and forth as often as you want.

When you are finished editing the page, find the “Commit changes” heading under
the editor.  Immediately underneath it is a pair of entry fields where you
should describe what change you made.  This is not required, but it can be very
helpful later when looking at the history of the page.  After that, click on the
green “Commit changes” button.

If you want to create a new page, navigate to the directory that it belongs in,
and click the “Create new file” button near the top right.  Give it a name, and
then edit and save the page the same way as above.

If you want to delete a page, navigate to the file containing the content for
that page, and click the trash can icon (right next to the pencil).

If you want to add a file that isn't a page — like an image that will be shown
on a page, or a PDF file that vill be referenced by a page — navigate to the
directory that it belongs in, and click on the “Upload files” button near the
top right.

**In all of these cases,** your changes will be applied immediately to the
“sandbox” site at [new.scholacantorum.org](https://new.scholacantorum.org).
You should visit that site to be sure your changes work as you intend.  The
sandbox site looks exactly like the production site except for the pink banner
at the top.  Note that ticket purchases, donations, etc. on the sandbox site are
fake; they don't actually charge any card.

After testing your changes on the sandbox site, you can publish them to the
production site ([scholacantorum.org](https://scholacantorum.org)) by entering
your publish password and clicking the “Publish” button in the pink bar.  (If
you don’t have a publish password, have someone who does have one review your
changes and publish them for you.)

## Page Formatting

Most pages of the site are written in Markdown format, which is plain English
with some simple formatting rules:

* `*word*` gives an italicized *word*
* `**word**` gives a bold-face **word**
* `# Heading` gives a page heading
* `## Heading` gives a second-level heading (etc.)
* `[Hyperlink text](url)` gives a hyperlink to the URL
* `![image name](image-filename)` embeds an image
* `---` (three or more hyphens) gives a horizontal line
* Paragraphs are separated by blank lines

Here's a [cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) with lots of other things you can do in Markdown.  And, if you’re familiar with HTML, you can also put raw HTML into the file.  Keep
that to a minimum, though; it will will be hard for others to maintain.
