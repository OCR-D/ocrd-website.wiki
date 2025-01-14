This processor can determine the font style (e.g. *italic*, **bold**,
<ins>underlined</ins>) and font family text recognition results.

`ocrd-tesserocr-fontshape` can either use existing segmentation or
segment on-demand. It can detect the following font styles:
  * `fontSize`
  * `fontFamily`
  * `bold`
  * `italic`
  * `underlined`
  * `monospace`
  * `serif`

**Note:** `ocrd-tesserocr-fontshape` needs the old, pre-LSTM models to work at
all. You can use the pre-installed `osd` (which is purely rule-based), but
there might be better alternatives for your language and script. You can still
get the old models from Tesseract's Github repo at the [last
revision](https://github.com/tesseract-ocr/tessdata/commit/3cf1e2df1fe1d1da29295c9ef0983796c7958b7d)
before the [LSTM
models](https://github.com/tesseract-ocr/tessdata/commit/4592b8d453889181e01982d22328b5846765eaad)
replaced them, usually under the same name. (Thus, `deu.traineddata` used to be
a rule-based model but now is an LSTM model. `deu-frak.traineddata` is still
only available as rule-based model and was complemented by the new LSTM models
`deu_latf.traineddata` and `script/Fraktur.traineddata`.) If you do need one of the
models that was replaced completely, then you should at least rename the old
one (e.g. to `deu3.traineddata`).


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
    <tr data-processor="ocrd-tesserocr-fontshape">
      <td>ocrd-tesserocr-fontshape</td>
      <td><code>-P model osd -P padding 2</code></td>
      <td>Download other pre-LSTM models <a href="https://github.com/tesseract-ocr/tessdata/commit/3cf1e2df1fe1d1da29295c9ef0983796c7958b7d">from GitHub</a></td>
      <td><code>ocrd-tesserocr-fontshape -I OCR-D-OCR -O OCR-D-OCR-FONT</code></td>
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
