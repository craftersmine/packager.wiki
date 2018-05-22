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