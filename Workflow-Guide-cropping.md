In this processing step, a document image is taken as input and the page
is cropped to the content area only (i.e. without noise at the margins or facing pages) by marking the coordinates of the page frame.
We strongly recommend to execute this step if your images are not cropped already (i.e. only show the page of a book without a ruler,
footer, color scale etc.). Otherwise you might run into severe segmentation problems.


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
        <a href="https://ocr-d.de/assets/workflow/denoised.png"><img src="https://ocr-d.de/assets/workflow/denoised.png" alt=""></a>
      </td>
      <td>
        <a href="https://ocr-d.de/assets/workflow/OCR-D-IMG-CROP_0001.png"><img src="https://ocr-d.de/assets/workflow/OCR-D-IMG-CROP_0001.png" alt=""></a>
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
    <tr data-processor="ocrd-anybaseocr-crop">
      <td>ocrd-anybaseocr-crop</td>
      <td></td>
      <td>The input image has to be binarized and <br>should be deskewed for the module to work.</td>
      <td><code>ocrd-anybaseocr-crop -I OCR-D-BIN -O OCR-D-CROP</code></td>
    </tr>
    <tr data-processor="ocrd-tesserocr-crop">
      <td>ocrd-tesserocr-crop</td>
      <td></td>
      <td>Cannot cope well with facing pages (textual noise is detected as text).</td>
      <td><code>ocrd-tesserocr-crop -I OCR-D-BIN -O OCR-D-CROP</code></td>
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
