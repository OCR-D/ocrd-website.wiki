This processor recognizes text in segmented lines.

An overview on the existing model repositories and short descriptions on the most important models can be found [here](https://ocr-d.de/en/models).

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
    <tr data-processor="ocrd-tesserocr-recognize">
      <td>ocrd-tesserocr-recognize</td>
      <td><code>-P model Fraktur</code><br/>
        <code>model "GT4HistOCR_50000000.997_191951</code>
      </td>
      <td>Recommended <br/> Model can be found <a href="https://ub-backup.bib.uni-mannheim.de/~stweil/ocrd-train/data/Fraktur_5000000/">here</a><br/>/tessdata_best/GT4HistOCR_50000000.997_191951.traineddata)</td>
      <td><code>TESSDATA_PREFIX="/test/data/tesseractmodels/" ocrd-tesserocr-recognize -I OCR-D-DEWARP-LINE -O OCR-D-OCR -P model Fraktur</code></td>
    </tr>
    <tr data-processor="ocrd-calamari-recognize">
      <td>ocrd-calamari-recognize</td>
      <td><code>-P checkpoint "/path/to/models/*.ckpt.json"</code></td>
      <td>
        Recommended<br/>Model can be found <a href="https://ocr-d-repo.scc.kit.edu/models/calamari/GT4HistOCR/model.tar.xz">here</a>; you need
    to **pass your local path to the model on your hard drive** as parameter value for this processor to work!
      </td>
      <td><code>ocrd-calamari-recognize -I OCR-D-DEWARP-LINE -O OCR-D-OCR -P checkpoint /path/to/models/\*.ckpt.json</code></td>
    </tr>
  </tbody>
</table>


**Note:** For `ocrd-tesserocr` the environment variable `TESSDATA_PREFIX` has
to be set to point to the directory where the used models are stored. (The
directory should at least contain the following models: `deu.traineddata`,
`eng.taineddata`, `osd.traineddata`)


**Note:** If you want to go on with the optional post correction, you should also set the `textequiv_level` to `glyph` or in the case of
`ocrd-calamari-recognize` at least `word` (which is already the default for `ocrd-tesserocr-recognize`).

## Notes on parameter usage

E.g.

  * *which parameters do you use with what values?*
  * *which parameters are insufficiently documented?*
  * *which aspects of a processor should be parameterizable but are not?*

## Notes on document-specific usage

E.g. *which processors worked best with what material?* -- feel free to post sample images here, too.
