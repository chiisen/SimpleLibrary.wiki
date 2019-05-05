
```csharp
// 利用 GMail 寄信
// 透過 AutoFac 特化專案的 Logger 方法給 SimpleLibrary.S3 使用
ContainerBuilder builder_ = new ContainerBuilder();
builder_.RegisterType<MyLogger>().As<ILogger>();

GMail mail_ = new GMail("emailAddress@email.com", "emailpassword", builder_);
List<string> to_ = new List<string>
{
    "someone@gmail.com"
};
mail_.SendMessage("displayName", "subject", "body", to_);
```