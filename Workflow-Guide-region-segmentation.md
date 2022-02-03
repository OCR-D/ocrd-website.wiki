In this processing step, an (optimized) document image is taken as an input and the
image is segmented into the various regions, including columns.
Segments are also classified, either coarse (text, separator, image, table, ...) or fine-grained (paragraph, marginalia, heading, ...).

**Note:** The `ocrd-tesserocr-segment`, `ocrd-tesserocr-recognize`, `ocrd-eynollah-segment`, `ocrd-sbb-textline-detector` and
`ocrd-cis-ocropy-segment` processors do not only segment the page, but
also the text lines within the detected text regions in one
step. Therefore with those (and only with those!) processors you don't need to
segment into lines in an extra step and can continue with [step 13 - line-level dewarping](#step-13-dewarping-line-level).

**Note:** If you use `ocrd-tesserocr-segment-region`, which uses only bounding
boxes instead of polygon coordinates, then you should post-process via
`ocrd-segment-repair` with `plausibilize=True` to obtain better results without
large overlaps. _Alternatively_, consider using the all-in-one capabilities of
`ocrd-tesserocr-segment` and `ocrd-tesserocr-recognize`, which can do region
segmentation and line segmentation (and optionally also text recognition) in
one step by querying Tesseract's internal iterator (accessing the more precise
polygon outlines instead of just coarse bounding boxes with lots of
hard-to-recover overlap). _Alternatively_, run with `shrink_polygons=True`
(accessing that same iterator to calculate convex hull polygons).

**Note:** All the `ocrd-tesserocr-segment*` processors internally delegate to
`ocrd-tesserocr-recognize`, so you can replace calls to these task-specific
processors with calls to `ocrd-tesserocr-recognize` with specific parameters:

<table>
  <thead><tr><th>processor call</th><th><code>ocrd-tesserocr-recognize</code> parameters</th></tr></thead>
  <tbody>
    <tr>
      <td>ocrd-tesserocr-segment-region -P overwrite_regions true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level region -P segmentation_level region -P overwrite_segments true</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-table -P overwrite_cells true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level cell -P segmentation_level cell -P overwrite_segments true</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-line -P overwrite_lines true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level line -P segmentation_level line -P overwrite_segments true</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-word -P overwrite_words true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level word -P segmentation_level word -P overwrite_segments true</td>
    </tr>
  </tbody>
</table>

**Note:** The three parameters `segmentation_level`, `textequiv_level` and
`model` define the behavior of `ocrd-tesserocr-recognize`:

* `segmentation_level` determines the *highest level* to segment. Use `"none"` to disable segmentation altogether, i.e. only recognize existing segments.
* `textequiv_level` determines the *lowest level* to segment. Use `"none"` to segment until the lowest level (`"glyph"`) and disable recognition altogether, only analyse layout.
* `model` determines the model to use for text recognition. Use `""` or do not set at all to disable recognition, i.e. only analyse layout.

Examples:
* To segment existing regions into lines (and only lines) only: `segmentation_level="line"`, `textequiv_level="line"`, `model=""`
* To segment existing regions into lines (and only lines) and recognize text: `segmentation_level="line"`, `textequiv_level="line"`, `model="Fraktur"`

For detailed descriptions of behaviour and options, see [tesserocr's README](https://github.com/OCR-D/ocrd_tesserocr/blob/master/README.md) and
`ocrd-tesserocr-recognize/segment/segment-region/segment-table/segment-line/segment-word --help` help.


<table class="before-after">
  <thead>
    <tr>
      <th>&nbsp;</th>
      <th>&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://ocr-d.de/assets/workflow/OCR-D-IMG-CROP_0001.png"><img src="https://ocr-d.de/assets/workflow/OCR-D-IMG-CROP_0001.png" alt=""></a>
      </td>
      <td>
        <a href="https://ocr-d.de/assets/workflow/seg-page.PNG"><img src="https://ocr-d.de/assets/workflow/seg-page.PNG" alt=""></a>
      </td>
    </tr>
  </tbody>
</table>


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
    <tr data-processor="ocrd-tesserocr-segment">
      <td>ocrd-tesserocr-segment</td>
      <td><code>-P find_tables false -P shrink_polygons true</code></td>
      <td>Recommended. Will reuse internal tesseract iterators to produce a complete segmentation with tight polygons instead of bounding boxes where possible</td>
      <td><code>ocrd-tesserocr-segment -I OCR-D-DEWARP-PAGE -O OCR-D-SEG -P find_tables false -P shrink_polygons true</code></td>
    </tr>
    <tr data-processor="ocrd-eynollah-segment">
      <td>ocrd-eynollah-segment</td>
      <td><code>-P models</code></td>
      <td>Models can be found <a href="https://qurator-data.de/eynollah/models_eynollah.tar.gz)">here</a> or downloaded with the <a href="https://ocr-d.de/en/models">OCR-D resource manager</a>; <br/>
      If you didn't download the model with the <code>resmgr</code>, for <code>model</code> you need to <strong>pass the absolute path on your hard drive</strong> as parameter value.</td>
      <td><code>ocrd-eynollah-segment -I OCR-D-IMG -O OCR-D-SEG -P models default</code></td>
    </tr>
    <tr data-processor="ocrd-sbb-textline-detector">
      <td>ocrd-sbb-textline-detector</td>
      <td><code>-P model modelname</code></td>
      <td>Models can be found <a href="https://qurator-data.de/sbb_textline_detector/">here</a> or downloaded with the <a href="https://ocr-d.de/en/models">OCR-D resource manager</a>; <br/>
      If you didn't download the model with <code>resmgr</code>, for <code>model</code> you need to <strong>pass the local filesystem path</strong> as parameter value.</td>
      <td><code>ocrd-sbb-textline-detector -I OCR-D-DEWARP-PAGE -O OCR-D-SEG-LINE -P model /path/to/model</code></td>
    </tr>
    <tr data-processor="ocrd-cis-ocropy-segment">
      <td>ocrd-cis-ocropy-segment</td>
      <td><code>-P level-of-operation page</code></td>
      <td></td>
    <td><code>ocrd-cis-ocropy-segment -I OCR-D-DEWARP-PAGE -O OCR-D-SEG-LINE -P level-of-operation page</code></td>
    </tr>
    <tr data-processor="ocrd-tesserocr-segment-region">
      <td>ocrd-tesserocr-segment-region</td>
      <td><code>-P find_tables false</code></td>
      <td>Recommended</td>
      <td><code>ocrd-tesserocr-segment-region -I OCR-D-DEWARP-PAGE -O OCR-D-SEG-REG -P find_tables false -P shrink_polygons true</code></td>
    </tr>
    <tr data-processor="ocrd-segment-repair">
      <td>ocrd-segment-repair</td>
      <td><code>-P plausibilize true</code></td>
      <td>Only to be used after <code>ocrd-tesserocr-segment-region</code></td>
      <td><code>ocrd-segment-repair -I OCR-D-SEG-REG -O OCR-D-SEG-REPAIR -P plausibilize true</code></td>
    </tr>
    <tr data-processor="ocrd-anybaseocr-block-segmentation">
      <td>ocrd-anybaseocr-block-segmentation</td>
      <td><code>-P block_segmentation_model mrcnn_name</code> -P block_segmentation_weights /path/to/model/block_segmentation_weights.h5</code></td>
      <td>For available models take a look at <a href="https://github.com/OCR-D/ocrd_anybaseocr/tree/master/ocrd_anybaseocr/models">this site</a> ocr download them via <a href="https://ocr-d.de/en/models">OCR-D resource manager</a>; 
      If you didn't use <code>resmgr</code>, you need to <strong>pass the local filesystem path</strong> as parameter value.</td>
      <td><code>ocrd-anybaseocr-block-segmentation -I OCR-D-DEWARP-PAGE -O OCR-D-SEG-REG -P block_segmentation_model mrcnn_name -P block_segmentation_weights /path/to/model/block_segmentation_weights.h5</code></td>
    </tr>
    <tr data-processor="ocrd-pc-segmentation">
      <td>ocrd-pc-segmentation</td>
      <td></td>
      <td></td>
      <td><code>ocrd-pc-segmentation -I OCR-D-DEWARP-PAGE -O OCR-D-SEG-REG</code></td>
    </tr>
    <tr data-processor="ocrd-detectron2-segment">
      <td>ocrd-detectron2-segment</td>
      <td></td>
      <td>For available models, any model for <a href="https://github.com/facebookresearch/detectron2">Detectron2</a> forks trained on document layout analysis datasets can be integrated; instructions and examples can be found <a href="https://github.com/bertsky/ocrd_detectron2#models">here</a></td>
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

`ocrd-tesserocr-segment-region` tends to produce `floating_regions` on non-standard layout like lists, e.g. found in newspapers. It furthermore struggles with multicolumn texts like http://tudigit.ulb.tu-darmstadt.de/show/Gue-11660-24

`ocrd-sbb-textline-detector` does no segmentation into headings, paragraph and regions, but is quite good with finding text regions.

`ocrd-tesserocr-segment-region` with `-P find_tables true` subsequently needs a separate segmentation step for the table regions using `ocrd-tesserocr-segment-table` (see https://github.com/OCR-D/ocrd_tesserocr/issues/134 and https://github.com/OCR-D/ocrd_all/issues/190 for details) or `ocrd-cis-ocropy-segment` with `-P level-of-operation table`.
