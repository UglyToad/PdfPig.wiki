Text exporters deal with the task of transforming a pdf page, into a text representation, while keeping as much information about the layout as possible. 3 different formats are currently available:
- [__PAGE__](https://github.com/UglyToad/PdfPig/wiki/Export#page) (xml format)
- [__ALTO__](https://github.com/UglyToad/PdfPig/wiki/Export#alto) (xml format)
- [__hOcr__](https://github.com/UglyToad/PdfPig/wiki/Export#hocr) (html format)

# [PAGE](https://github.com/UglyToad/PdfPig/blob/master/src/UglyToad.PdfPig/Export/PageXmlTextExporter.cs)
## Description
The PAGE (Page Analysis and Ground-Truth Elements) Format is an _XML-based page image representation framework that records information on image characteristics (image borders, geometric distortions and corresponding corrections, binarisation etc.) in addition to layout structure and page content._ – [PRImA Research Lab](https://www.primaresearch.org/publications/ICPR2010_Pletschacher_PAGE)

You can use PRImA Research Lab's [LayoutEvalGUI](https://www.primaresearch.org/tools/PerformanceEvaluation) software to open the exported file.

## References
- https://www.primaresearch.org/publications/ICPR2010_Pletschacher_PAGE
- http://www.primaresearch.org/tools
- https://github.com/PRImA-Research-Lab/PAGE-XML

## Usage
Using the `DefaultWordExtractor` and `RecursiveXYCut`:

```csharp
PageXmlTextExporter pageXmlTextExporter = new PageXmlTextExporter(
	DefaultWordExtractor.Instance,
	RecursiveXYCut.Instance);

using (var document = PdfDocument.Open(@"document.pdf"))
{
	for (var i = 0; i < document.NumberOfPages; i++)
	{
		var page = document.GetPage(i + 1);

		// Convert page to text
		string xml = pageXmlTextExporter.Get(page);

		// Save text to an xml file
		File.WriteAllText("document.pagexml.xml", xml);
	}
}
```

## Results
Opening the exported xml file in PRImA Research Lab's [LayoutEvalGUI](https://www.primaresearch.org/tools/PerformanceEvaluation):

![page xml example](https://github.com/UglyToad/PdfPig/blob/master/documentation/Document%20Layout%20Analysis/page%20xml%20example.png)

# [ALTO](https://github.com/UglyToad/PdfPig/blob/master/src/UglyToad.PdfPig/Export/HOcrTextExporter.cs)
## Description
_ALTO (Analyzed Layout and Text Object) is an open XML Schema developed by the EU-funded project called METAe.
The standard was initially developed for the description of text OCR and layout information of pages for digitized material. The goal was to describe the layout and text in a form to be able to reconstruct the original appearance based on the digitized information - similar to the approach of a lossless image saving operation._ – [Wikipedia](https://en.wikipedia.org/wiki/ALTO_(XML))

You can use PRImA Research Lab's [LayoutEvalGUI](https://www.primaresearch.org/tools/PerformanceEvaluation) software to open the exported file.

## References
- https://www.loc.gov/standards/alto/
- https://github.com/altoxml
- https://en.wikipedia.org/wiki/ALTO_(XML)

## Usage
Using the `NearestNeighbourWordExtractor` and `DocstrumBoundingBoxes`:

```csharp
AltoXmlTextExporter altoXmlTextExporter = new AltoXmlTextExporter(
	NearestNeighbourWordExtractor.Instance,
	DocstrumBoundingBoxes.Instance);

using (var document = PdfDocument.Open(@"document.pdf"))
{
	for (var i = 0; i < document.NumberOfPages; i++)
	{
		var page = document.GetPage(i + 1);

		// Convert page to text
		string xml = altoXmlTextExporter.Get(page);

		// Save text to an xml file
		File.WriteAllText("document.altoxml.xml", xml);
	}
}
```

## Results
Opening the Alto xml file in should yield the same result as for the [PAGE xml](https://github.com/UglyToad/PdfPig/wiki/Export#results) format.

# [hOCR](https://github.com/UglyToad/PdfPig/blob/master/src/UglyToad.PdfPig/Export/HOcrTextExporter.cs)
## Description
_hOCR is an open standard of data representation for formatted text obtained from optical character recognition (OCR). The definition encodes text, style, layout information, recognition confidence metrics and other information using Extensible Markup Language (XML) in the form of Hypertext Markup Language (HTML) or XHTML._ – [Wikipedia](https://en.wikipedia.org/wiki/HOCR)

## References
- http://kba.cloud/hocr-spec/1.2/
- https://github.com/kba/hocr-spec
- https://en.wikipedia.org/wiki/HOCR
- https://github.com/kba/hocrjs

## Usage
### Simple case
Using the `DefaultWordExtractor` and `DocstrumBoundingBoxes`:

```csharp
HOcrTextExporter hocrTextExporter = new HOcrTextExporter(
	DefaultWordExtractor.Instance,
	DocstrumBoundingBoxes.Instance);

using (var document = PdfDocument.Open(@"document.pdf"))
{
	for (var i = 0; i < document.NumberOfPages; i++)
	{
		var page = document.GetPage(i + 1);

		// Convert page to text
		string html = hocrTextExporter.Get(page);

		// Save text to an html file
		File.WriteAllText("document.hocr.html", html);
	}
}
```

### Advanced case
Using the `DefaultWordExtractor` and `DocstrumBoundingBoxes` and adding the reference to the __hocrjs__ script (more on hocrjs [here](https://github.com/kba/hocrjs)):

```csharp
HOcrTextExporter hocrTextExporter = new HOcrTextExporter(
	DefaultWordExtractor.Instance,
	DocstrumBoundingBoxes.Instance);

using (var document = PdfDocument.Open(@"document.pdf"))
{
	for (var i = 0; i < document.NumberOfPages; i++)
	{
		var page = document.GetPage(i + 1);

		// Convert page to text, adding a reference to hocrjs script
		string html = hocrTextExporter.Get(page, useHocrjs: true);

		// Save text to an html file
		File.WriteAllText("document.hocr.html", html);
	}
}
```
## Results
Viewing the exported html file using [hocrjs](https://github.com/kba/hocrjs):

![hocr example](https://github.com/UglyToad/PdfPig/blob/master/documentation/Document%20Layout%20Analysis/hocr%20example.png)