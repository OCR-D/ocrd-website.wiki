In this processing step, the recognized text is corrected by statistical error modelling, language modelling, and word modelling (dictionaries, morphology and orthography).

**Note:** Most tools benefit strongly from input which includes alternative OCR hypotheses. Currently, models for `ocrd-cor-asv-ann-process`
are optimised for input from specific OCR models, whereas `ocrd-cis-postcorrect` expects input from multi-OCR alignment. For more information, see [this presentation](https://vdhd2021.hypotheses.org/176) at vDHd 2021 (held on 23rd May 2021) ([slides](https://dhd-ag-ocr.github.io/slides/OCR@vDHd-Z3.pdf) / [video](https://meet.gwdg.de/playback/presentation/2.0/playback.html?meetingId=db36b9cd45a79838b121a8b68270a85734c8f026-1621428290680) in German)

**Note:** There is some overlap with [text alignment](https://github.com/OCR-D/ocrd-website/wiki/Workflow-Guide-text-alignment) here, which can also be used (or contribute to) post-correction.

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
      <td><code>-P textequiv_level word -P model_file modelname</code></td>
      <td>Pre-trained models can be found <a href="https://github.com/ASVLeipzig/cor-asv-ann-models">here</a> and <a href="https://git.informatik.uni-leipzig.de/ocr-d/cor-asv-ann-models">here</a> or downloaded via the <a href="https://ocr-d.de/en/models">OCR-D resource manager</a>;
      <br/>If you didn't download the model with <code>resmgr</code>, for <code>model_file</code> you need to <b>pass the local filesystem path</b>
      as parameter value.
     (Relative paths are resolved from the workspace directory or the environment variable <code>CORASVANN_DATA</code>.)
     There is no default <code>model_file</code>.</td>
      <td><code>ocrd-cor-asv-ann-process -I OCR-D-OCR -O OCR-D-PROCESS -P textequiv_level word -P model_file /path/to/model/model.h5</code></td>
    </tr>
    <tr data-processor="ocrd-cis-postcorrect">
      <td>ocrd-cis-postcorrect</td>
      <td><code>-P profilerPath /path/to/profiler.bash -P profilerConfig ignored -P nOCR 2 -P model /path/to/model/model.zip</code></td>
        <td>
      The <code>profilerConfig</code> parameters can be specified in a JSON file. If you do not want to use a profiler, you can set the value for <code>profilerConfig</code> to <code>ignored</code>.
      In this case, your <code>profiler.bash</code> should look like this:<pre><code>
#!/bin/bash
cat > /dev/null
echo '{}'
</code></pre>
      For <code>model</code> you need to <b>pass the local filesystem path</b> as parameter value.
      There is no default <code>model</code>.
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
