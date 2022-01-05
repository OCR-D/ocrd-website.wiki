All the images should be binarized right at the beginning of your workflow.
Many of the following processors require binarized images. Some implementations
(for deskewing, segmentation or recognition) may produce better results using
the original image. But these can always retrieve the raw image instead of the
binarized version automatically.

In this processing step, a scanned colored /gray scale document image is taken
as input and a black and white binarized image is produced. This step should
separate the background from the foreground.

**Note:** Binarization tools usually provide a threshold parameter which allows
you to increase or decrease the weight of the foreground. This is optional and
can be especially useful for images which have not been enhanced.

<table class="before-after">
  <tbody>
    <tr>
      <td>
        <a href="https://ocr-d.de/assets/workflow/Original.png"><img src="https://ocr-d.de/assets/workflow/Original.png"/></a>
      </td>
      <td>
        <a href="https://ocr-d.de/assets/workflow/OCR-D-BIN_0001-BIN_sauvola.png"><img src="https://ocr-d.de/assets/workflow/OCR-D-BIN_0001-BIN_sauvola.png"/></a>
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
      <th>Remark</th>
      <th>Call</th>
  </tr>
  </thead>
  <tbody>
    <tr data-processor="ocrd-olena-binarize">
      <td>ocrd-olena-binarize
      </td>
      <td><code>-P impl wolf -P k 0.10</code>
      </td>
      <td>Fast</td>
      <td class="processor-call">
        <code>ocrd-olena-binarize -I OCR-D-IMG -O OCR-D-BIN</code>
      </td>
    </tr>
    <tr data-processor="ocrd-cis-ocropy-binarize">
        <td>ocrd-cis-ocropy-binarize</td>
        <td><code>-P threshold 0.1</code></td>
        <td>Fast</td>
        <td><code>ocrd-cis-ocropy-binarize -I OCR-D-IMG -O OCR-D-BIN</code></td>
      </tr>
    <tr data-processor="ocrd-sbb-binarize">
      <td>ocrd-sbb-binarize</td>
      <td><code>-P model</code></td>
      <td>Recommended; pre-trained models can be downloaded from <a href="https://qurator-data.de/sbb_binarization/">here</a> or via the <a href="https://ocr-d.de/en/models">OCR-D resource manager</a></td>
      <td><code>ocrd-sbb-binarize -I OCR-D-IMG -O OCR-D-BIN -P model modelname</code></td>
 </tr>
	<tr data-processor="ocrd-skimage-binarize">
      <td>ocrd-skimage-binarize</td>
      <td><code>-P k 0.10</code></td>
      <td>Slow</td>
      <td><code>ocrd-skimage-binarize -I OCR-D-IMG -O OCR-D-BIN</code></td>
    </tr>
    <tr data-processor="ocrd-doxa-binarize">
      <td>ocrd-doxa-binarize</td>
      <td><code>-P algorithm ISauvola</code></td>
      <td>Fast</td>
      <td><code>ocrd-doxa-binarize -I OCR-D-IMG -O OCR-D-BIN</code></td>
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
