In this processing step the produced PAGE XML files can be converted to ALTO,
PDF, hOCR or text files. Note that ALTO and hOCR can also be converted into
different formats whereas the PDF version of PAGE XML OCR results is a widely
accessible format that can be used as-is by expert and layman alike.

#### Available processors

<table class="processor-table">
<thead>
    <tr>
      <th>Processor</th>
      <th>Parameter</th>
      <th>Remarks</th>
      <th>Call</th>
    </tr>

</thead>
<tbody>
    <tr data-processor="ocrd-fileformat-transform">
      <td>ocrd-fileformat-transform</td>
      <td><pre><code>-P from-to "alto2.0 alto3.0"
      # or "alto2.0 alto3.1"
      # or "alto2.0 hocr"
      # or "alto2.1 alto3.0"
      # or "alto2.1 alto3.1"
      # or "alto2.1 hocr"
      # or "alto page"
      # or "alto text"
      # or "gcv hocr"
      # or "hocr alto2.0"
      # or "hocr alto2.1"
      # or "hocr text"
      # or "page alto"
      # or "page hocr"
      # or "page text"
      </code></pre>
      </td>
      <td>As the value consists of two words, when using <code>-P</code> form it has to be enclosed in quotation marks.<br/>
      If you want to save all OCR results in one file, you can use the following command: <pre>cat OCR* > full.txt</pre>
    </td>
      <td><code>ocrd-fileformat-transform -I OCR-D-OCR -O OCR-D-ALTO</code></td>
    </tr>
   <tr data-processor="mets-mods2tei">
      <td><a href="https://github.com/slub/mets-mods2tei">mets-mods2tei</a></td>
      <td><pre>--ocr -T FULLTEXT -I OCR-D-IMG</pre></td>
      <td>Not a processor CLI, processes the workspace METS, generating a single TEI (<a href="https://deutschestextarchiv.de/doku/basisformat/">DTABf-formatted</a>) for the whole document. Only takes ALTO input, so usually needs a prior <code>ocrd-fileformat-transform -I OCR-D-OCR -O FULLTEXT -P from-to "page alto"</code>.
    </td>
      <td><code>mm2tei --ocr -T FULLTEXT -I OCR-D-IMG -O TEI.xml</code></td>
    </tr>
   <tr data-processor="ocrd-page2tei">
      <td><a href="https://github.com/bertsky/ocrd_page2tei">ocrd-page2tei</a></td>
      <td></td>
      <td>generates a single TEI (using <a href="https://github.com/dariok/page2tei">page2tei</a> XSLT with Saxon) for the whole document.
    </td>
      <td><code>ocrd-page2tei -I OCR-D-OCR -O OCR-D-TEI</code></td>
    </tr>
    <tr data-processor="ocrd-pagetopdf">
      <td>ocrd-pagetopdf</td>
      <td><pre><code>{
  # font file name to use for rendering text
  "font": "AletheiaSans.ttf",
  # fix (invalid) negative coordinates
  "negative2zero": true,
  # concatenate to multi-page PDF (empty for none)
  "multipage": "name_of_pdf",
  # multi-page PDF page labels
  "pagelabel": "pageId",
  # render text on this hierarchy level
  "textequiv_level": "word",
  # draw polygon outlines in the PDF (empty for none)
  "outlines": "line"
}</code></pre>
      </td>
      <td></td>
      <td><code>ocrd-pagetopdf -I OCR-D-OCR -O OCR-D-PDF -P textequiv_level word</code></td>
    </tr>
    <tr data-processor="ocrd-segment-extract-pages">
      <td>ocrd-segment-extract-pages</td>
      <td><code>-P mimetype image/png -P transparency true</code></td>
      <td>Get page images (cropped and deskewed as annotated; raw and binarized) and mask images (color-coded for regions) along with JSON files for region annotations (custom and <a href="https://cocodataset.org/#format-data">COCO</a> format).</td>
      <td><code>ocrd-segment-extract-pages -I OCR-D-SEG-REGION -O OCR-D-IMG-PAGE,OCR-D-IMG-PAGE-BIN,OCR-D-IMG-PAGE-MASK</code></td>
    </tr>
    <tr data-processor="ocrd-segment-extract-regions">
      <td>ocrd-segment-extract-regions</td>
      <td><code>-P mimetype image/png -P transparency true</code></td>
      <td>Get region images (cropped, masked and deskewed as annotated) along with JSON files for region annotations (custom format).</td>
      <td><code>ocrd-segment-extract-regions -I OCR-D-SEG-REGION -O OCR-D-IMG-REGION</code></td>
    </tr>
    <tr data-processor="ocrd-segment-extract-lines">
      <td>ocrd-segment-extract-lines</td>
      <td><code>-P mimetype image/png -P transparency true</code></td>
      <td>Get text line images (cropped, masked and deskewed as annotated) along with text files (Ocropus convention) and JSON files for line annotations (custom format).</td>
      <td><code>ocrd-segment-extract-lines -I OCR-D-SEG-LINE -O OCR-D-IMG-LINE</code></td>
    </tr>
    <tr data-processor="ocrd-segment-extract-words">
      <td>ocrd-segment-extract-words</td>
      <td><code>-P mimetype image/png -P transparency true</code></td>
      <td>Get word images (cropped, masked and deskewed as annotated) along with text files (Ocropus convention) and JSON files for word annotations (custom format).</td>
      <td><code>ocrd-segment-extract-words -I OCR-D-SEG-WORD -O OCR-D-IMG-WORD</code></td>
    </tr>
    <tr data-processor="ocrd-segment-extract-glyphs">
      <td>ocrd-segment-extract-glyphs</td>
      <td><code>-P mimetype image/png -P transparency true</code></td>
      <td>Get glyph images (cropped, masked and deskewed as annotated) along with text files (Ocropus convention) and JSON files for glyph annotations (custom format).</td>
      <td><code>ocrd-segment-extract-glyphs -I OCR-D-SEG-GLYPH -O OCR-D-IMG-GLYPH</code></td>
    </tr>
    <tr data-processor="ocrd-segment-from-masks">
      <td>ocrd-segment-from-masks</td>
      <td><pre><code>-P colordict '{
  "#969696": "TableRegion", 
  "#00FF00": "TextRegion:page-number", 
  "#FFFF00": "TextRegion:heading", 
  "#00FFFF": "GraphicRegion:logo", 
  "#0000FF": "TextRegion:subject", 
  "#FF0000": "TextRegion:catch-word", 
  "#FF00FF": "TextRegion:footnote", 
  "#646464": "TextRegion:paragraph" }'</code></pre></td>
      <td>Import mask images as region segmentation. If <code>colordict</code> is empty, defaults to PageViewer color scheme (also written by <code>ocrd-segment-extract-pages</code>).</td>
      <td><code>ocrd-segment-from-masks -I OCR-D-SEG-PAGE,OCR-D-IMG-PAGE-MASK -O OCR-D-SEG-REGION</code></td>
    </tr>
    <tr data-processor="ocrd-segment-from-coco">
      <td>ocrd-segment-from-coco</td>
      <td></td>
      <td>Import <a href="https://cocodataset.org/#format-data">COCO</a> format region segmentation (also written by <code>ocrd-segment-extract-pages</code>).</td>
      <td><code>ocrd-segment-from-coco -I OCR-D-SEG-PAGE,OCR-D-SEG-COCO -O OCR-D-SEG-REGION</code></td>
    </tr>

</tbody>
</table>

## Notes on parameter usage

E.g.

  * *which parameters do you use with what values?*
  * *which parameters are insufficiently documented?*
  * *which aspects of a processor should be parameterizable but are not?*

## Notes on document-specific usage

E.g. *which processors worked best with what material?* -- feel free to post sample images here, too.
