The home page has a main article, a set of sidebar articles, and some [[metadata]].

## Main Article

The main article of the home page is in [`home/index.md`](/scholacantorum/public-site/blob/master/home/index.md).

## Home Page Metadata

The metadata for the home page is in `_index.md` in the root directory.  It provides the `title` and `description` of the home page (see [[metadata]] for details).

The metadata also defines '/home' as an alias that redirects to the home page, because the previous generation web site's home page was at `/home`, and many people probably have it bookmarked.

The `resources` section of the metadata for
  The main article is in `home/index.md`, and all of the other `home/*.md` files are the sidebar articles.

The home page comprises these files:

File | Contents
--- | ---
`_index.md`      | Metadata for the home page
`home/index.md`  | Main article
`home/*.md`      | Sidebar articles
`home/ogimg.png` | [[Social media image|Social Media Images]] for the home page
`home/*`         | Resources used by the above
