To create an open-source site similar to [Express docs](https://github.com/strongloop/expressjs.com):

1. Export content of APIC space to HTML.  (This space now contains the source documentation for LoopBack, which is duplicated in pages with the same title in the LB space.)
2. Convert/strip HTML to markdown using script.
3. Split export file into multiple files (one per article).
4. Get image content from Confluence.
5. Commit .md and image files to repo.

NOTE: It might be better to export to Word and then convert the Word files to markdown.  See [How can doc/docx files be converted to markdown or structured text?](http://stackoverflow.com/questions/16383237/how-can-doc-docx-files-be-converted-to-markdown-or-structured-text).

Other references:
- https://domchristie.github.io/to-markdown/ Online HTML to MD converter.
- http://pandoc.org/

Now, all the articles are in the repo in markdown.  Next we need to create the organization/navigation:

1. Create directories for the navigation hierarchy.  We could leave them all in one dir, but easier to manage and work with if organized into multiple dirs.
1. Figure out best way to implement navigation.  Should it be a side-nav as it is currently, or some kind of top-of-the-page menu system as on http://expressjs.com?

References:
- https://gist.github.com/kasperisager/9416313