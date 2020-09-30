In this processing step, the recognized text is corrected by statistical error modelling, language modelling, and word modelling (dictionaries,
morphology and orthography).

**Note:** Most tools benefit strongly from input which includes alternative OCR hypotheses. Currently, models for `ocrd-cor-asv-ann-process`
are optimised for input from single OCR engines, whereas `ocrd-cis-postcorrect` expects input from multi-OCR alignment.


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
    <tr data-processor="ocrd-cor-asv-ann-process">
      <td>ocrd-cor-asv-ann-process</td>
      <td><code>{"textequiv_level":"word","model_file":"/path/to/model/model.h5"}</code></td>
      <td>Models can be found <a href="https://github.com/ASVLeipzig/cor-asv-ann-models">here</a>; you need to **pass your local path to the model on your hard drive**
    as parameter value for this processor to work!</td>
      <td><code>ocrd-cor-asv-ann-process -I OCR-D-OCR -O OCR-D-PROCESS -P textequiv_level word -P model_file /path/to/model/model.h5</code></td>
    </tr>
    <tr data-processor="ocrd-cis-postcorrect">
      <td>ocrd-cis-postcorrect</td>
      <td><code>
      {"profilerPath": "/path/to/profiler.bash","profilerConfig": str,"nOCR": int,"model": "/path/to/model/model.zip"}
      </code></td>
        <td>
      The various parameters should be specified in a JSON file. If you don't want to use a profiler, you can set the value for "profilerConfig" to
      "ignored". In this case, your profiler.bash should look like this:
      `#!/bin/bash
      cat > /dev/null
      echo '{}'`
      you need to **pass your local path to the model on your hard drive** as parameter value for this processor to work!
      </td>
      <td><code>ocrd-cis-postcorrect -I OCR-D-ALIGN -O OCR-D-CORRECT -p postcorrect.json</code></td>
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
