To create an open-source site similar to [Express docs](https://github.com/strongloop/expressjs.com):

1. Export content of APIC space to HTML.  (This space now contains the source documentation for LoopBack, which is duplicated in pages with the same title in the LB space.)
2. Convert/strip HTML to markdown using script.
4. Get image content from Confluence.

## Conversion from HTML to markdown

### Front matter

Every markdown file must start with some Jekyll front-matter that looks like this:
```
---
title: The article title goes here
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/lb3/The-file-name-goes-here.html
summary:
---
```

NOTE: The three dashes before and after front-matter are required.

### Article content

### Links

### Images

### Macros




---
### Note
I'm assuming we can convert the HTML to markdown without too much trouble, but I'm keeping this here for reference in case we need it.

In case it's easier to export to Word and then convert the Word files to markdown.  See [How can doc/docx files be converted to markdown or structured text?](http://stackoverflow.com/questions/16383237/how-can-doc-docx-files-be-converted-to-markdown-or-structured-text).

Other references:
- https://domchristie.github.io/to-markdown/ Online HTML to MD converter.
- http://pandoc.org/

References:
- https://gist.github.com/kasperisager/9416313