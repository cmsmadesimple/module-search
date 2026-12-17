# Search

Add a visitor search form to a CMS Made Simple site. Search returns results from indexed pages and modules that register their content with the search index.

## Display the search form

Place this Smarty tag in a page for a dedicated search screen or in a shared template to make the form available across the site.

```smarty
{Search}
```

Search for a distinctive phrase from an active page to check that the form returns the expected result.

## Exclude content from the index

Inactive pages are excluded automatically. To keep an active page out of search results, add this HTML comment to the page.

```html
<!-- pageAttribute: NotSearchable -->
```

Place the comment in a template only if you intend to exclude **every page using that template**. Remove the comment to allow those pages to be indexed again.

Excluding a page from search does not prevent visitors from opening its URL. Apply access controls separately to any restricted content.
