If you want to change a page on the site, go to the corresponding page in this
repository.  Just above the page content, you’ll see a bar with a light gray
background.  On the right side of that bar are “Raw”, “Blame”, and “History”
buttons.  To the right of those buttons is a pencil icon.  Click on the pencil
icon to edit the page.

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

## Page Formatting

Most pages of the site have an `.md` extension, which means they are written in
Markdown format.  This is plain English with some simple formatting rules:

* `*word*` gives an italicized *word*
* `**word**` gives a bold-face **word**
* `# Heading` gives a page heading
* `## Heading` gives a second-level heading (etc.)
* `[Hyperlink text](url)` gives a hyperlink to the URL
* `---` (three or more hyphens) gives a horizontal line
* Paragraphs are separated by blank lines

Here's a [cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
with lots of other things you can do in Markdown.  And, if you’re familiar with
HTML, you can also put raw HTML into the file.  Keep that to a minimum, though;
it will will be hard for others to maintain.
