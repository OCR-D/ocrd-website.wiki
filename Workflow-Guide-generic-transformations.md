Sometimes PAGE-XML annotations need to be processed specially to make a workflow's processors interoperate properly. For example, a text producing processor might forget to make `TextEquiv` consistent between hierarchy levels, or it might be necessary to remove specific region types. Also, repairing minor syntactic or semantic deficiencies is usually required for export or visualization, like removing empty `ReadingOrder` and dead `@regionRef`s, ensuring each `TextEquiv` has a `Unicode`, or fixing negative or floating-point coordinates. While it is always possible to do that ad-hoc via scripts, it might help formulate this as a proper workflow step via processor CLI.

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
    <tr data-processor="ocrd-page-transform">
      <td>ocrd-page-transform</td>
      <td><code>-P xsl page-remove-regions.xsl -P xslt-params "-s type=ImageRegion"</code></td>
      <td>Many <a href="https://bertsky.github.io/workflow-configuration/#usage">useful XSLTs</a> come as preinstalled resources, but can be passed any XSL file. Specify <code>mimetype</code> if the output is not PAGE-XML anymore</td>
    <td><code>ocrd-page-transform</code></td>
    </tr>
  </tbody>
</table>

## Notes
