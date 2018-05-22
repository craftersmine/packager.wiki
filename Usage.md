## Reading files into memory
1. Create an instance of `OnDemandPackage` from `craftersmine.Packager.Lib.Core`
```csharp
OnDemandPackage _package = new OnDemandPackage("packagepath.cmpkg");
```
1. Call one of those methods: `ReadBytes(string filename)`, `ReadLines(string filename)`, `ReadText(string)`
```csharp
byte[] file = _package.ReadBytes("filename.ext");
```
## Extracting files from package
1. Create an instance of `Extractor` from `craftersmine.Packager.Lib.Core`
```csharp
Extractor _extractor = new Extractor("packagepath.cmpkg", "directoryToExtract");
```
1. Call method `Extract()` to start extract
```csharp
_extractor.Extract();
```
* You can handle `ExtractingEvent` and `ExtractingDoneEvent` to get properties about extraction like `ExtractingPercentage` or something else

## Creating your package from list of files
1. Create an instance of `PackageFile` from `craftersmine.Packager.Lib.Core`
```csharp
PackageFile _packageFile = new PackageFile("internal-name_and_filename");
```
1. Populate filelist by calling `AddFile(@"fullpath\toFile.ext")`, be sure you and destination computer have enough memory to load large files
* You can also remove file by call `RemoveFile("filename", "ext")` or clear whole filelist by call `ClearFilelist()`
1. Create an instance of `Packager` from `craftersmine.Packager.Lib.Core`
```csharp
Packager _packager = new Packager("destinationDirectory", _packageFile);
```
1. Call method `Pack()` to start packing
* You can handle `PackingEvent` and `PackingDoneEvent` to get properties about packing like `PackingPercentage` or something else

## Getting information about package
Call method `AnalyzePackage("package.cmpkg")` of `Analyzer` class from `craftersmine.Packager.Lib.Core` that return `PackageMetadata` which contains info about package
```csharp
PackageMetadata packageMeta = Analyzer.AnalyzePackage("package.cmpkg");
```