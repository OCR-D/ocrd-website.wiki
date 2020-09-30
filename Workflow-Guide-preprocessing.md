Optionally, you can start off your workflow by enhancing your images, which can be vital for the following binarization. In this processing step,
the raw image is taken and enhanced by e.g. grayscale conversion, brightness normalization, noise filtering, etc.

**Note:** `ocrd-preprocess-image` can be used to run arbitrary shell commands for preprocessing (original or derived) images, and can be seen as a generic OCR-D wrapper for many of the following workflow steps, provided a matching external tool exists. (The only restriction is that the tool must not change image size or the position/coordinates of its content.)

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
    <tr data-processor="ocrd-im6convert">
      <td>ocrd-im6convert</td>
      <td><code>-P output-format image/tiff</code></td>
      <td>for <code>output-options</code> see <a href="https://imagemagick.org/script/command-line-options.php">IM Documentation</a></td>
      <td><code>ocrd-im6convert -I OCR-D-IMG -O OCR-D-ENH -P output-format image/tiff</code></td>
    </tr>
    <tr data-processor="ocrd-preprocess-image">
      <td>ocrd-preprocess-image</td>
      <td>
      <code>-P input_feature_filter binarized</code><br/>
      <code>-P output_feature_added binarized</code><br/>
      <code>-P command "scribo-cli sauvola-ms-split '@INFILE' '@OUTFILE' --enable-negate-output"</code>
      </td>
      <td>for parameters and command examples (presets) see <a href="https://github.com/bertsky/ocrd_wrap#ocr-d-processor-interface-ocrd-preprocess-image">the Readme</a></td>
      <td><code>
    ocrd-preprocess-image -I OCR-D-IMG -O OCR-D-PREP -P output_feature_added binarized -P command "scribo-cli sauvola-ms-split @INFILE @OUTFILE --enable-negate-output"
    </code></td>
    </tr>
    <tr data-processor="ocrd-skimage-normalize">
      <td>ocrd-skimage-normalize</td>
      <td></td>
      <td></td>
      <td><code>ocrd-skimage-normalize -I OCR-D-IMG -O OCR-D-NORM</code></td>
    </tr>
  <tr data-processor="ocrd-skimage-denoise-raw">
      <td>ocrd-skimage-denoise-raw</td>
      <td></td>
      <td></td>
      <td><code>
    ocrd-skimage-denoise-raw -I OCR-D-IMG -O OCR-D-DENOISE
    </code></td>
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
