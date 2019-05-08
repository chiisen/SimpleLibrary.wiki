```csharp
string userId_ = ConfigurationManager.AppSettings["LineUserId"];
string url_    = ConfigurationManager.AppSettings["LineUrl"];
string apikey_ = ConfigurationManager.AppSettings["LineApiKey"];

ContainerBuilder builder_ = new ContainerBuilder();
builder_.RegisterType<MyLogger>().As<ILogger>();

Line notify_ = new Line(url_, userId_, apikey_, builder_);
notify_.Notify(message);
```