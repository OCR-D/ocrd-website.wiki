## How to create ALTO for DFG Viewer

This example workflow from UB Mannheim uses OCR-D processors to modify an existing METS file in order to make new OCR results available for the DFG Viewer.

The ALTO files were created from PAGE XML as part of `ocrd process`:

<pre>
ocrd process [...] 'fileformat-transform -I OCR-D-OCR-TESS -O FULLTEXT2 -P from-to "page alto"'
</pre>

> **Note:** Depending on the OCR-D workflow (e.g. whether or not cropping is used, what hierarchy level the OCR text is annotated on) and preferences (e.g. reading order representation, ALTO version), additional settings for the [ALTO converter](https://github.com/kba/page-to-alto) might be necessary. These can be passed as an additional argument `script-args`. For example:
> <pre>
> ocrd-fileformat-transform -I OCR-D-OCR-TESS -O FULLTEXT2 -P from-to "page alto" -P script-args "--no-check-words --dummy-word --no-check-border --reading-order reading-order --textline-order index --trailing-dash-to-hyp --skip-empty-lines"
> </pre>

OCR-D also creates a METS file, but here the original METS file is processed further:

<pre>
# Change to directory with new OCR results.
cd /var/www/html/fileadmin/digi/477429599/ocrd-20200923

# Copy original METS file.
cp ../477429599.xml .

# Remove existing fulltext.
ocrd workspace -m 477429599.xml remove-group --recursive --force FULLTEXT

# Add new ALTO files from OCR results in directory FULLTEXT2.
ocrd workspace -m 477429599.xml bulk-add --regex '^.*/FILE_(?P<pageid>.*)_.*\.xml$' --page-id 'PHYS_{{ pageid }}' --file-grp FULLTEXT --mimetype text/xml --url 'alto/477429599_{{ pageid }}.xml' FULLTEXT2/*.xml

# Replace local file references for ALTO files by URLs.
perl -pi -e 's,LOCTYPE.*alto,LOCTYPE="URL" xlink:href="https://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/ocrd-20200923/alto,' 477429599.xml
</pre>

The new METS file is available from https://digi.bib.uni-mannheim.de/fileadmin/digi/477429599/ocrd-20200923/477429599.xml and can be shown with the DFG Viewer at https://dfg-viewer.de/show?tx_dlf[id]=https%3A%2F%2Fdigi.bib.uni-mannheim.de%2Ffileadmin%2Fdigi%2F477429599%2Focrd-20200923%2F477429599.xml.

So it is possible to compare for example the [ABBYY Finereader OCR](https://dfg-viewer.de/show?id=9&tx_dlf%5Bid%5D=https%3A%2F%2Fdigi.bib.uni-mannheim.de%2Ffileadmin%2Fdigi%2F477429599%2F477429599.xml&tx_dlf%5Bpage%5D=55) for page 55 with [OCR-D Tesseract OCR](https://dfg-viewer.de/show?id=9&tx_dlf%5Bid%5D=https%3A%2F%2Fdigi.bib.uni-mannheim.de%2Ffileadmin%2Fdigi%2F477429599%2Focrd-20200923%2F477429599.xml&tx_dlf%5Bpage%5D=55).