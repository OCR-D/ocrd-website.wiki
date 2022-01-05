In this processing step, GT annotation and segmentation results are matched
and evaluated.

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
    <tr>
      <td>ocrd-segment-evaluate</td>
      <td>
      <code>-P level-of-operation region</code>
      <code>-P only-fg true</code>
      <code>-P ignore-subtype true</code>
      <code>-P for-categories TextRegion,TableRegion</code>
      </td>
      <td>alpha</td>
    <td><code>ocrd-segment-evaluate -I OCR-D-GT-SEG,OCR-D-SEG -O OCR-D-SEG-EVAL</code></td>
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
