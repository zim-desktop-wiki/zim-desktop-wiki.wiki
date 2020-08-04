# Markdown support

## Plan

1. Add configuration options to switch to different parser & different file extension - **Done**, see commit [be4d7](https://github.com/zim-desktop-wiki/zim-desktop-wiki/commit/be4d741dc3e0d0777c3e1a7593a1d9a0d469495a)
   * Parser is always sub-module of `zim.formats` - default is "wiki", can be switched for a to-be-developed markdown parser
   * Default file format is ".txt", allow setting other values like ".md"
   * Both should be pre-notebook options in `notebook.zim` - GUI options to be added once fully functional
2. Add a parser for markdown formatting & ensure serializing gives back input
   * To be implemented in `zim.formats.markdown`
   * Output for the parser must be zim internal "parsetree" object
   * The "dumper" needs to convert this parsetree back in markdown, supporting the same features
3. Make the editor (`zim.gui.pageview`) properly work with the markdown feature set
   * Page object should have an attribute for the format used, pageview can than access the format object to check for feature info
4. Add GUI options in "create new notebook" to select markdown vs zim wiki format
5. Add function to "import" an existing notebook into a new one to allow migrating to a new format or file layout

## Resources

* See https://github.github.com/gfm/ for detailed documentation on how to parse markdown and a full test suite
* See https://pandoc.org/MANUAL.html#pandocs-markdown for useful suggestions for markdown extensions

## Open Issues

1. Markdown does not support indented paragraphs
   * Proposal: mis-use markdown blockquotes for indenting

2. Markdown does not support inline objects 
   * Proposal: use "fenced code blocks" with an info line that contains the object type

3. Markdown does not allow setting parameters on images
   * Either use `<img>` syntax with custom attributes or look at pandoc for extension syntax

4. Zim does not support blockquotes - could be implemented using inline objects, but see #1

5. Zim does not support paragraphs and other blocks within list items
   * Easy enough to fix in internal format and loading of the page in the "pageview"
   * Needs attention for behavior of updating lists, renumbering lists, indenting list item etc. while interactive editing -- no showstopper if broken in first version

6. Markdown supports inline html
   * Use inline object to show the html - do not try to parse it

7. Need to define markdown extension for checkboxes in lists - all states as used by zim ?

8. Markdown has an escape character to prevent formatting - when serializing from zim ensure to properly escape all unformatted content

9. What format to use for page links? Zim's internal link structure is well aligned with the rest of the application but will not be recognized by other MarkDown parsers. If converting to file links, some hint is needed on whether it was a relative or floating link. If we do it zim specific might prefix with e.g. "zim-page://" but this get's ugly quite quickly.

## Notes

Parsing strategy outlined in https://github.github.com/gfm/ calls for a 2-step parsing of inline sequences, first tokenizing and then grouping start and end tags. Actually 2 times a 2-step pass, once for code, links and inline HTML and once for other inlines.

The same tokenizer could be used when serializing to decide where an escape character is in order.
