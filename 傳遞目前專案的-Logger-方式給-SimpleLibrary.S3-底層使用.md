MyLogger 是使用 DI 框架 AutoFac 主要目的是要傳遞目前專案的 Logger 方式給 SimpleLibrary.S3 底層使用
使用方法如下程式碼範例：

```csharp
public class MyLogger : ILogger
{
    public void Print(string msg, Color color)
    {
        // 寫入專案呼叫 Logger 的方式傳遞給 SimpleLibrary.S3 底層使用
        Log.Print(msg, color);
    }
}
```