_In computer vision, document layout analysis is the process of identifying and categorizing the regions of interest in the scanned image of a text document. A reading system requires the __segmentation of text zones__ from __non-textual ones__ and the arrangement in their correct __reading order__. Detection and __labeling of the different zones__ (or blocks) as text body, illustrations, math symbols, and tables embedded in a document is called geometric layout analysis. But text zones play different logical roles inside the document (titles, captions, footnotes, etc.) and this kind of __semantic labeling__ is the scope of the logical layout analysis._ – [Wikipedia](https://en.wikipedia.org/wiki/Document_layout_analysis)

In our case, we are using the pdf document itself instead of image representation.

# Word extractors
TO DO

## Nearest Neighbour method
TO DO

# [Page segmenters](https://github.com/BobLd/PdfPig/blob/master/src/UglyToad.PdfPig/DocumentLayoutAnalysis/IPageSegmenter.cs)
TO DO
## Default method
TO DO

## Recursive XY Cut method
### Description
_The recursive X-Y cut is a top-down page segmentation technique that decomposes a document image recursively into a set of rectangular blocks._ – Wikipedia

The algorithm works in a top-down manner because it starts at the page level, then scan it from left to right to find a large enough gap between words. Once the gap is found, a vertical cut is made at this level and the page is now separated in two blocks. Then the algorithm start scanning from bottom to top each block in order to find a large enough gap, and once it is found, a horizontal cut is made. This 2-step process is repeated until no cut is possible.

Once all blocks are discovered, lines of text are simply created by grouping words by their bottom coordinate and ordering them from left to right.

### References
- https://en.wikipedia.org/wiki/Recursive_X-Y_cut
- [_Recursive X-Y Cut using Bounding Boxes of Connected Components_](https://www.researchgate.net/publication/220860850_Recursive_X-Y_cut_using_bounding_boxes_of_connected_components) by Jaekyu Ha, Robert M.Haralick and Ihsin T. Phillips

### Usage
```
                using (var document = PdfDocument.Open(pdfPath))
                {
                    for (var i = 0; i < document.NumberOfPages; i++)
                    {
                        var page = document.GetPage(i + 1);
                        var words = page.GetWords();

                        var blocks = RecursiveXYCut.Instance.GetBlocks(words);

                        foreach (var block in blocks)
                        {
                            // Do something
                        }
                    }
                }
```



