// 壓縮指定目錄內的所有檔案到 zip 檔案內
```csharp
// 透過 AutoFac 特化專案的 Logger 方法給 SimpleLibrary.Zip 使用
ContainerBuilder builder_ = new ContainerBuilder();
builder_.RegisterType<MyLogger>().As<ILogger>();

Zip zip_ = new Zip(builder_);
zip_.ZipTo(@"C:\CSharpDLL\nupkg.zip", @"C:\nupkg");
```