# A Practicioner's View on Binarization

This page aims at providing an idea of how to approach binarization and image enhancement from the OCR-D user perspective. It will aggregate information on possible processors and parameters, general recommendations, and a few select pathological/hard examples, with hints on inter-dependencies with other processing steps.

## Tools

As discussed in the [workflow guide](https://ocr-d.de/en/workflows), it can be beneficial to do binarization repeatedly on both the raw (uncropped) page and the cropped page, the text/table regions, or the text lines. However, not all processors are capable of running on all hierarchy levels or when some binarization is already present.

Also, not all algorithms cope well with unnormalized/unenhanced images (with too low/high contrast, too low/high brightness, far-off white point, noise, optical distortion). Thus, there's a strong connection with _image preprocessing_ (like raw denoising).

Moreover, some algorithms produce quite noisy results. This _can_ be favourable for recognition (if the model is trained appropriately), but almost always degrades segmentation quality. Also, after binarization there is usually no need for very high pixel density images. Thus, there's a strong connection with _image postprocessing_ (like binary denoising and downscaling).

Furthermore, at least for the class of adaptive algorithms, there is an additional interdependency. Methods like Sauvola or Niblack require setting an adequate _window size_ (such that windows are always likely to include both text and background, of sufficient variance, but are still local "enough"). Thus, there's a strong connection with DPI (pixel density of the input images), especially _DPI metadata_.

... list processors as in the workflow table, with short remarks; also available now: `ocrd-preprocess-image` wrapping arbitrary external binarization or image enhancement tools.

## Recommendations

... what to do under which circumstances, source media, resolution etc.

## Examples

1. This image has been provided by Jochen Barth (UB Heidelberg):
![low-contrast+rupture](https://user-images.githubusercontent.com/38561704/78817891-23456700-79d4-11ea-8eaf-46ed9e28be04.png)
![ocrd-olena-binarize+sauvola-ms-split+default-k](https://user-images.githubusercontent.com/38561704/78818288-b8486000-79d4-11ea-9b3a-9664fa2d4564.png)
![ocrd-olena-binarize+sauvola-ms-split+k-0.05](https://user-images.githubusercontent.com/38561704/78818168-8b944880-79d4-11ea-8228-9b9e1bfa3a91.png)

1. This image has been provided by Kay-Michael Würzner (SLUB):
![low-contrast+ink-setoff](https://files.gitter.im/wrznr/cXOP/FILE_0037_ORIGINAL.jpg)

... processor/parameter options, preprocessing options, discussion, more examples

## Discussion

[@jbarth-ubhd](https://gitter.im/OCR-D/Lobby?at=5f2bf201a2fddd664428c7a5):

> sauvola + kim is recommended in https://ocr-d.de/en/workflows for binarization, but sauvola parameter k is depended on black and white level. The wolf algorithm works independed of black and white level (does not need an individual parameter). singh is second best, sauvola-ms-split produces the thinnest of acceptable results. See https://digi.ub.uni-heidelberg.de/diglitData/v/olena-20200709.tif (multi-layer tif with different methods {method label at bottom} & black&white&noise-Levels)

> Reminder: https://ocr-d.de/en/workflows : ocrd-cis-ocropy-segment: » R. S.: »Please don't use Ocropy for region segmentation! This is a very crude early attempt« K.-M. W.: »R. S. is absolutely right: ocrd-cis-ocropy-segment has its merits for line segmentation but is not usable for region segmentation«

