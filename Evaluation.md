# OCR-D - evaluation of workflows and intermediate results

<!-- BEGIN-MARKDOWN-TOC -->
* [Problem statement](#problem-statement)
* [Tasks](#tasks)
	* [Preprocessing](#preprocessing)
	* [Segmentation](#segmentation)
	* [Recognition / Post-correction](#recognition--post-correction)
* [Tools](#tools)
	* [PRImA LayoutEval](#prima-layouteval)
	* [Dinglehopper](#dinglehopper)
	* [cor-asv-ann-evaluate](#cor-asv-ann-evaluate)
	* [ocreval](#eddieantonio--ocreval)
	* [Leptonica / pyleptonica](#leptonica--pyleptonica)
	* [impactcentre/ocrevalUAtion](#impactcentreocrevaluation)
	* [qurator-spk/ocrd_repair_inconsistencies](#qurator-spkocrd_repair_inconsistencies)
	* [language-tool](#language-tool)
	* [digital-eval](#digital-eval)
* [Data](#data)
	* [structural GT (for preprocessing and segmentation)](#structural-gt-for-preprocessing-and-segmentation)
	* [textual GT (for recognition)](#textual-gt-for-recognition)
* [Articles](#articles)
* [Outlook](#outlook)

<!-- END-MARKDOWN-TOC -->

## Problem statement

Which data and tools can we use to objectively measure quality and compare results of both complete workflows and individual steps (beyond final text Character Error Rate) on a non-representative sample?

## Tasks

### Preprocessing

1. Pixel-by-pixel comparison (e.g. for binarization: what percentage of black pixels in the output are also black in the GT)
2. Connected-component statistics, specialised measures (e.g. of vertical/horizontal projection profiles)
3. RGB/Grayscale entropy or other general purpose image measures
4. downstream segmentation quality/accuracy
5. downstream recognition quality (gotcha)
6. compare image histogram data with an ideal histogram or simple histogram classification (especially grayscale images) to determine what kind/how much preprocessing is needed in terms of saturation, hue, contrast, brightness, ...

@cneud: e.g. this is the state-of-the-art for binarization evaluation for example (sadly, tools are not made open/available by the authors)
- http://www.cenparmi.concordia.ca/ICFHR2008/Proceedings/papers/cr1133.pdf
- http://docshare02.docshare.tips/files/27693/276932155.pdf


### Segmentation

https://github.com/OCR-D/ocrd_segment/wiki/SegmentationEvaluation

### Recognition / Post-correction

1. Edit distance of characters/words after text alignment with GT
2. Edit distance or precision/recall after indexing GT (ignoring reading order and/or textline order and/or reading direction – "bag of words")
3. (only for post-correction:) precision/recall of correction

complementing historical dictionaries:
- canonicalization of historic orthography (via hybrid stochastic and linguistic modelling) at BBAW: http://www.deutschestextarchiv.de/doku/software#cab
   note: has no rejection or confidence scoring, so every historical input will get an analysis
- decanonicalization of modern orthography (called _historical patterns_) at CIS: https://github.com/cisocrgroup/Resources/tree/master/lexica (includes references)
   note: is always fuzzy, so inputs will always produce many different historical candidates


## Tools

### PRImA LayoutEval

https://www.primaresearch.org/alternative_download_links.html

https://www.dropbox.com/s/ky53r9k79tb0ywz/LayoutEvaluation_1.9.132.zip?dl=0

(partial source code:) https://github.com/PRImA-Research-Lab/prima-layout-eval

(partial documentation:) https://github.com/PRImA-Research-Lab/prima-layout-eval/blob/master/doc/liblayouteval.pdf

### ocrd-segment-evaluate

A Free Software reimplementation of PRIMA LayoutEval in Python has been begun by @bertsky and @wrznr:
  * https://github.com/OCR-D/ocrd_segment/blob/master/ocrd_segment/evaluate.py
  * https://github.com/OCR-D/ocrd_segment/wiki
  * https://github.com/OCR-D/ocrd_segment/wiki/SegmentationEvaluation

### Dinglehopper

https://github.com/qurator-spk/dinglehopper

… text alignment CER/WER (mean) per page, visual comparison

### cor-asv-ann-evaluate

https://github.com/ASVLeipzig/cor-asv-ann

… text alignment CER (mean+variance) with (multi-OCR) aggregation across pages/documents, confusion statistics, various metrics and normalization options (GT levels)

### eddieantonio / ocreval

https://github.com/eddieantonio/ocreval

... ISRI evaluation tools with Unicode fixes

### Leptonica / pyleptonica

https://github.com/jsbueno/pyleptonica


### impactcentre/ocrevalUAtion

https://github.com/impactcentre/ocrevalUAtion

### qurator-spk/ocrd_repair_inconsistencies

https://github.com/qurator-spk/ocrd_repair_inconsistencies

### language-tool

Service for Dictionary Look-ups, already 25 Languages integrated, access via WEB-API

https://github.com/languagetool-org/languagetool

### digital-eval

Tool for OCR evaluation of large, structured data sets with +1.000 items.
Includes string-based evaluations based on normalized edit distance, as well as IR-Metrics and connector for dictionary metric based on language-tool (if present in containerized mode).

https://github.com/ulb-sachsen-anhalt/digital-eval

## Data

Where can we find challenging, yet well-annotated data to test such evaluations?

### structural GT (for preprocessing and segmentation)

How about OCR-D structure GT (1000pages DTA) @tboenig ?

### textual GT (for recognition)

How about OCR-D structure+text GT?

## Articles

* [Automatische Qualitätsverbesserung von Fraktur-Volltexten aus der Retrodigitalisierung am Beispiel der Zeitschrift Die Grenzboten](https://www.o-bib.de/article/view/2016H1S32-55)

## Outlook

- Which eval tools could be wrapped with an OCR-D CLI with manageable effort?
- What methodology do we use to evaluate processors, parameters and workflows? (GT curation, error/quality aggregation/slicing across meta-data, overall CER vs step-specific measures, )
- How should evaluation fit into an OCR-D workflow runtime management (i.e. should missing a threshold value trigger the workflow to fail? The page? Should we reuse the ValidationReport mechanics used elsewhere?)
