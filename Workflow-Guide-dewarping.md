In this processing step, a document image is taken as input and the text lines are straightened or stretched
if they are curved. The input image has to be binarized for the module to work.


<table class="before-after">
  <thead>
    <tr>
      <th>&nbsp;</th>
      <th>&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
      <a href="https://ocr-d.de/assets/workflow/OCR-D-IMG-TO-DEWARP_0005.png"><img src="https://ocr-d.de/assets/workflow/OCR-D-IMG-TO-DEWARP_0005.png" alt=""></a>
      </td>
      <td>
      <a href="https://ocr-d.de/assets/workflow/OCR-D-IMG-DEWARPEP_0005.png"><img src="https://ocr-d.de/assets/workflow/OCR-D-IMG-DEWARPEP_0005.png" alt=""></a>
      </td>
    </tr>
  </tbody>
</table>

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
    <tr data-processor="ocrd-anybaseocr-dewarp">
      <td>ocrd-anybaseocr-dewarp</td>
      <td>
        <code>-P pix2pixHD /path/to/pix2pixHD/</code><br/>
        <code>-P model_name:/path/to/pix2pixHD/models</code>
      </td>
      <td>For available models take a look at this <a href="https://github.com/OCR-D/ocrd_anybaseocr/tree/master/ocrd_anybaseocr/models">site</a> or use the [OCR-D resource manager](https://ocr-d.de/en/models) <br> Parameter <code>model_name</code> is misleading. Given directory has to contain a file named ‘latest_net_G.pth’ <br> <strong>GPU required!</strong></td>
      <td>
        <code>ocrd-anybaseocr-dewarp -I OCR-D-DESKEW-PAGE -O OCR-D-DEWARP-PAGE -p '{\"pix2pixHD\":\"/path/to/pix2pixHD/\",\"model_name\":\"/path/to/pix2pixHD/models\"}'</code>
      </td>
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
