After you have successfully processed your images, the results should be saved and archived. OLA-HD is
a longterm archive system which works as a mixture between an archive system and a repository. For further
details on OLA-HD see the extensive [concept paper](https://github.com/subugoe/OLA-HD-IMPL/blob/master/docs/OLA-HD_Konzept.pdf).
You can also check out the [prototype](http://141.5.98.232/) to make sure, OLA-HD meets your needs and requirements.
To use the prototype, specify http://141.5.98.232/api as the endpoint parameter in your call.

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
    <tr data-processor="ocrd-olahd-client">
      <td>ocrd-olahd-client</td>
      <td>{
  "endpoint": "URL of your OLA-HD instance",
  "username": "X",
  "password": "*"
}</td>
      <td>the parameters should be written to a json file:<br/>
    echo '{  "endpoint": "URL of your OLA-HD instance",
  "username": "X",
  "password": "*"}' > olahd.json
    </td>
    <td><code>ocrd-olahd-client -I OCR-D-OCR -p olahd.json</code></td>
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
