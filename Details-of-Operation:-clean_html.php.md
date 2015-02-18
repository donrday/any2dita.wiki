# Details of Operation:

Most HTML found on the Web easily qualifies as "tag soup"--an admixture of styles and misunderstood markup usage. By involving PHP's DOM services in a cleanup pipeline, several advantages can be realized.

The entry point is function transformHTML() which takes as its parameters:
1. An HTML stream (this accommodates pasted input directly; for files, the controller (main.php)  gets content from the indicated URI into the stream. (<b>Note: </b>The next two parameters could probably be switched positionally. Just a note to self for now to see if this is worth the trouble.)
2. A list of tags to specifically strip from the file. For now, the logic for making use of this list has been commented out (it is simply a call to PHP's strip_tags function). The idea works, but frankly this can be done with more precision in the cleanup XSLT transforms. There may be cases were pre-removal before chunking is necessary, so the passing interface has been left in. 
3. The name of the xsl file to be used for the final transformation. This parameter enables you to call overrides that provide custom treatment (output to Lightweight DITA being the main expected purpose, but you could also go to DocBook or custom XSL as needed. Up to this transform, there is nothing specifically DITA about the internal form of the document.
4. The final optional parameter simply passed a token value into the processor for use in reporting. It is not used for now, but the slot is retained for future use.

## The basic algorithm

### Normalizing the characters

Depending on themes and browser settings, incoming HTML can be of any encoding. The first step is do run a set of character swaps on known problem codes into a neutral shortcode-based notation for passing through the rest of the conversion. On output, these shortcodes are converted back to their conventional Unicode based code points.

### Normalizing user shortcodes

Some content will have existing shortcodes that approximate standard XML equivalents. Shortcodes are not real markup and can't be parsed by the XSLT 1.0-based function currently native to PHP. At this stage, you can provide known mappings from the string convention to an XML equivalent that your final transform can further rectify as needed (`'{code_end}'` to `&lt;pre&gt;`, for example). Remaining apparent shortcodes are converted by regular expression into XML-wrapped names that you can provide handling for in your final XSL treatment.

### Normalizing the HTML

Most input HTML is NOT full pages but rather the selective content portion of a page. 

1. To start off, the fragment is wrapped with a basic html document structure to facilitate common handling the rest of the way.
2. This wrapped string is then identified as UTF-8 and parsed into HTML DOM using loadHTML() which has a happy byproduct of normalizing the tag soup issues; all unclosed or miswrapped elements WILL be closed, and the resulting object can be serialized as well formed XML.
3. The stream is now processed to use heading levels to evaluate hierarchical scope and insert `prototopic` intermediate wrappers.

### Outputting the XML result tree

1. This intermediate structured object is then reloaded into an XML DOM and XSLT processed using the stylesheet passed in the call (by default, _mid2html.xsl_). Output writing to individual DITA topic files occurs in this step

### Re-encoding the temporary character shortcodes

1. Simply a reversal of the original neutral shortcodes back into their Unicode character entity equivalents. Character entities are used instead of the codepoints themselves to enable ease of inspection in any text editor, or additional regex-based processing on that result stream based on the syntax. XML processors will normalize these into codepoints anyway, but having them in the source for now is a helpful feature for humans.

On re-reading this, I realize that the character recoding occurs only on the map; it needs to be applied to the intermediate file instead before the final transform. I'm not sure why this has not been a problem before but now I am flagging the order of operations as a **Must Review** item.

