# OCR-D wiki

Welcome to the OCR-D wiki, a companion to [the OCR-D website](https://ocr-d.de).

Here, we want to collect documentation, scripts, projects, tutorials, reviews
etc. from OCR-D users.

Feel free to add links to the [[Wiki homepage|Home]] or create a new wiki page.
Drop a line in the [OCR-D gitter chat](https://gitter.im/OCR-D/Lobby) if you do
so to inform your fellow OCR-D users.

## Official OCR-D links

* [OCR-D Website](https://ocr-d.de)
* [OCR-D Ground Truth Guidelines](https://ocr-d.de/en/gt-guidelines/trans)
* [OCR-D gitter chat](https://gitter.im/OCR-D/Lobby)
* [OCR-D GitHub organization](https://github.com/OCR-D)
* [[OCR-D Support Call in preparation of phase 3 of OCR-D|OCR D Support Call]]
* [Letters of Intent of projects for phase 3 of OCR-D](https://ocr-d.de/de/phase3)

## GitHub projects and wikis

* [tesseract-ocr/tesstrain](https://github.com/tesseract-ocr/tesstrain) - Makefile-based approach to training Tesseract 4+
* [tesseract-ocr/tesstrain wiki](https://github.com/tesseract-ocr/tesstrain/wiki) - Contains tutorials how to train tesseract with various datasets
* [cneud/ocr-gt](https://github.com/cneud/ocr-gt) - Collection of Ground Truth datasets usable for OCR training and evaluation
* [kba/awesome-ocr](https://github.com/kba/awesome-ocr) - Collection of various OCR and OCR-related projects

## Articles and tutorials

* [[Running OCR-D on different versions of Debian and Ubuntu|OCR-D on Debian and Ubuntu]]
* [[Running OCR-D on macOS|OCR-D on macOS]]
* [[Running OCR-D in Windows 10 with Windows Subsystem for Linux|OCR-D on Windows]]
* [[Running OCR-D on POWER8 (IBM pSeries)|OCR-D on POWER8]]
* [[Running browse-ocrd in a Docker container|browse ocrd in Docker]]
* [[OCR-D Installation on NVIDIA Jetson Nano and Xavier|OCR-D Installation on NVIDIA Jetson Nano and Xavier]]
* [Mapping between PAGE and ALTO](https://docs.google.com/document/d/1cCgHF-FTFkpGRFjZYE0LvvERajiVjJUDePscpN1IExw/edit)
* [Comparison of OCR formats (outdated)](https://github.com/UB-Mannheim/ocr-fileformat/wiki/Comparison-of-OCR-formats)
* [[A Practitioner's View on Binarization|A-Practicioner's-View-on-Binarization]]
* [[How to use the bulk-add command to generate workspaces from existing files|Workspace-Bulk-Add]]
* [[Evaluation of (intermediary) steps of an OCR workflow|Evaluation]]
* [[A quickstart guide to ocrd workspace|Intro ocrd workspace CLI]]
* [[Introduction to parameters in OCR-D|Intro parameters]]
* [[Introduction to OCR-D processors|Intro processors]]
* [[Introduction to OCR-D workflows|Intro workflows]]
* [[Visualizing (intermediate) OCR-D-results|Tools-for-Visualizing-(intermediate)-OCR-D-results]]
* [[Guide to updating ocrd workspace calls for 2.15.0+|Deprecated-in-2.15.0]]
* [[Introduction to Docker in OCR-D|Intro Docker]]
* [[How to import Abbyy-generated ALTO|How-to-import-Abbyy-generated-ALTO]]
* [[How to create searchable full-text data for DFG Viewer|How-to-create-searchable-Fulltext-Data-for-DFG-Viewer]]
* [[How to create ALTO for DFG Viewer|How-to-create-ALTO-for-DFG-Viewer]]
* [[Setup native CUDA Toolkit for Qurator tools on Ubuntu 18.04|Setup-native-CUDA-Toolkit-for-Qurator-tools-on-Ubuntu-18.04]]
* [[OCR-D Code Review Guidelines|OCR-D-Code-Review-Guidelines]]
* [[OCR-D Recommendations for Using CI in Your Repository|OCR-D-Recommendations-for-Using-CI-in-Your-Repository]]


## Discussions

* [[Open Tech Call - APIs - 2020-08-06|2020-08-06]]
* [[Open Tech Call - API / Workflows - 2020-08-20|2020-08-20]]

## Section on OCR-D-workflows

### Particular workflow steps

The following wiki pages are used to build the OCR-D website.

* [[Workflow Guide: preprocessing|Workflow-Guide-preprocessing]]
* [[Workflow Guide: binarization|Workflow-Guide-binarization]]
* [[Workflow Guide: cropping|Workflow-Guide-cropping]]
* [[Workflow Guide: denoising|Workflow-Guide-denoising]]
* [[Workflow Guide: deskewing|Workflow-Guide-deskewing]]
* [[Workflow Guide: dewarping|Workflow-Guide-dewarping]]
* [[Workflow Guide: region-segmentation|Workflow-Guide-region-segmentation]]
* [[Workflow Guide: clipping|Workflow-Guide-clipping]]
* [[Workflow Guide: line-segmentation|Workflow-Guide-line-segmentation]]
* [[Workflow Guide: resegmentation|Workflow-Guide-resegmentation]]
* [[Workflow Guide: text-recognition|Workflow-Guide-text-recognition]]
* [[Workflow Guide: text-alignment|Workflow-Guide-text-alignment]]
* [[Workflow Guide: post-correction|Workflow-Guide-post-correction]]
* [[Workflow Guide: ocr-evaluation|Workflow-Guide-ocr-evaluation]]
* [[Workflow Guide: adaptation-of-coordinates|Workflow-Guide-adaptation-of-coordinates]]
* [[Workflow Guide: generic-transformations|Workflow-Guide-generic-transformations]]
* [[Workflow Guide: dummy-processing|Workflow-Guide-dummy-processing]]
* [[Workflow Guide: format-conversion|Workflow-Guide-format-conversion]]
* [[Workflow Guide: archiving|Workflow-Guide-archiving]]
* [[Workflow Guide: recommended workflows|Workflow-Guide-recommendations]]


### Recommended workflows

* [[Successful Workflows for Particular Material (Template)|Successful Workflows for Particular Material (Template)]]
* [Selection of OCR-D workflows](https://github.com/OCR-D/ocrd-workflows)

## Videos

* [How to recognize text from images (Tesseract training with OCR-D)](https://www.youtube.com/watch?v=l-rCdHjCq1A)
* [How to recognize text from images (Tesseract training with OCR-D) - Part 2](https://www.youtube.com/watch?v=RPflvqqhdXs)
* [How to recognize text from images (Tesseract training with OCR-D) - Part 3](https://www.youtube.com/watch?v=l-rCdHjCq1A)

## Section on Ground Truth

### Questions and answers about special problems
* [[How to write a question on Ground Truth (Guideline)|GT-Guide-1-Aid]]
* [[GT Guide Currency symbol|GT Guide Währungssymbol]]
* [[GT Guide Transcription of incunabula|GT Guide Transkriptionsprobleme bei Inkunabeln]]
* [[GT Guide Transcription of incunabula some problemes with words|GT Guide Transcription of incunabula some problemes with words]]
* [[GT Guide Use special fonts|GT-Guide-Use-special-fonts]]