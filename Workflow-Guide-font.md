These processors can determine the font family (e.g. Antiqua, Fraktur,
Schwabacher) or font style (e.g. *italic*, **bold**).

**Note:** `ocrd-tesserocr-fontshape` can either use existing segmentation or segment on-demand. It can detect the following font styles:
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
`frk.traineddata` and `script/Fraktur.traineddata`.) If you do need one of the
models that was replaced completely, then you should at least rename the old
one (e.g. to `deu3.traineddata`).

**Note:** `ocrd-typegroups-classifier` can only annotate font families on page level but can detect a wider variety of fonts, including the confidence value (separated by colon). Supported `fontFamily` values:
  * `Antiqua`
  * `Bastarda`
  * `Fraktur`
  * `Gotico`-Antiqua
  * `Greek`
  * `Hebrew`
  * `Italic`
  * `Rotunda`
  * `Schwabacher`
  * `Textura`
  * `other_font`
  * `not_a_font`

**Note:** `ocrd-typegroups-classifier` only works on *non-binarized* RGB images.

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
      <td>Download other pre-LSTM models [from GitHub](https://github.com/tesseract-ocr/tessdata/commit/3cf1e2df1fe1d1da29295c9ef0983796c7958b7d)</td>
      <td><code>ocrd-tesserocr-fontshape -I SEG-WORD -O SEG-WORD-FONT</code></td>
    </tr>
    <tr data-processor="ocrd-typegroups-classifier">
      <td>ocrd-typegroups-classifier</td>
      <td><code>-P network /path/to/densenet121.tgc</code></td>
      <td>Download [`densenet121.tgc` from GitHub](https://github.com/seuretm/ocrd_typegroups_classifier/raw/master/ocrd_typegroups_classifier/models/densenet121.tgc)</td>
      <td><code>ocrd-typegroups-classifier -I OCR-D-IMG -O OCR-D-IMG-FONTS</code></td>
    </tr>
  </tbody>
</table>
