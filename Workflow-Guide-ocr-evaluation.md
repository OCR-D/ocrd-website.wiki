In this processing step, the text output of the OCR or post-correction can be evaluated by aligning with ground truth text and measuring the error rates.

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
    <tr data-processor="ocrd-dinglehopper">
      <td>ocrd-dinglehopper</td>
      <td></td>
      <td>For page-wise visual comparison (2 file groups). First input group should point to the ground truth.</td>
      <td><code>ocrd-dinglehopper -I OCR-D-GT,OCR-D-OCR -O OCR-D-EVAL</code></td>
    </tr>
    <tr data-processor="ocrd-cor-asv-ann-evaluate">
      <td>ocrd-cor-asv-ann-evaluate</td>
      <td>
      <code>-P metric historic-latin</code>
      <code>-P confusion 20</code>
      </td>
      <td>For document-wide aggregation (N file groups). First input group should point to the ground truth. 
      <br/>There is no output file group, it only uses logging. If you want to save the evaluation findings in a file, you could e.g. add <code>2> eval.txt</code> at the end of your command (or use <code>ocrd-make</code>).</td>
      <td><code>ocrd-cor-asv-ann-evaluate -I OCR-D-GT,OCR-D-OCR</code></td>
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
