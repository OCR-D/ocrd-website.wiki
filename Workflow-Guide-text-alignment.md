In this processing step, text results from multiple OCR engines (in different annotations sharing the same line segmentation) are aligned
into one annotation.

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
      <td>ocrd-cor-asv-ann-align</td>
      <td>
      <code>-P method majority</code>
      </td>
      <td></td>
    <td><code>ocrd-cor-asv-ann-align -I OCR-D-OCR1,OCR-D-OCR2,OCR-D-OCR3 -O OCR-D-ALIGN</code></td>
    </tr>
    <tr>
      <td>ocrd-cis-align</td>
      <td></td>
      <td></td>
    <td><code>ocrd-cis-align -I OCR-D-OCR1,OCR-D-OCR2,OCR-D-OCR3 -O OCR-D-ALIGN</code></td>
    </tr>
  </tbody>
</table>

#### Comparison

| | ocrd-cor-asv-ann-align | ocrd-cis-align |
| --- | --- | --- |
| **goal** | optimal aligned string (i.e. _as_ post-correction) | candidates for input _for_ ocrd-cis-postcorrect |
| **input arity** | N fileGrps | N fileGrps (first as "master") |
| **input constraints** | textlines must have common IDs | regions and textlines must be in same order |
| **input level** | textline (+ optionally words or glyphs for confidence) | textline (for strings) and word (for resegmentation) |
| **output** | PAGE with single-best TextEquiv per textline | PAGE with multiple aligned TextEquivs per textline |
| **alignment library** | `difflib.SequenceMatcher` | [`de.lmu.cis.ocrd.align`](https://github.com/cisocrgroup/ocrd-postcorrection/tree/master/src/main/java/de/lmu/cis/ocrd/align) |
| **alignment method** | true n-ary multi-alignment (closest pairs first), including lower level confidences | 1:n alignment with master also restricting allowable word-segmentation |
| **decision** | majority voting, confidence voting, or combination | no decision |


## Notes on parameter usage

E.g.

  * *which parameters do you use with what values?*
  * *which parameters are insufficiently documented?*
  * *which aspects of a processor should be parameterizable but are not?*

## Notes on document-specific usage

E.g. *which processors worked best with what material?* -- feel free to post sample images here, too.
