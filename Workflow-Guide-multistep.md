The procecssors in this group do more than one step in an OCR-D workflow. This
allows these processors to optimize the data flow, e.g. reusing more precise
internal data structures, instead of relying on the serialization of results by
a previous step. The downside of these processors is that they are less
interoperable with the granular processors, removing a certain amount of
control from the user and making the implementations more complex.

**Note:** All the `ocrd-tesserocr-segment*` processors internally delegate to
`ocrd-tesserocr-recognize`, so you can replace calls to these task-specific
processors with calls to `ocrd-tesserocr-recognize` with specific parameters:

<table>
  <thead><tr><th>processor call</th><th><code>ocrd-tesserocr-recognize</code> parameters</th></tr></thead>
  <tbody>
    <tr>
      <td>ocrd-tesserocr-segment-region -P overwrite_regions true -P find_tables false</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level none -P segmentation_level region -P overwrite_segments true -P find_tables false</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-table -P overwrite_cells true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level none -P segmentation_level cell -P overwrite_segments true</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-line -P overwrite_lines true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level none -P segmentation_level line -P overwrite_segments true</td>
    </tr>
    <tr>
      <td>ocrd-tesserocr-segment-word -P overwrite_words true</td>
      <td>ocrd-tesserocr-recognize -P textequiv_level none -P segmentation_level word -P overwrite_segments true</td>
    </tr>
  </tbody>
</table>

